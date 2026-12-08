<div align="center">

# Handy

**面向 macOS 14.0+ 的原生模块化效率工具箱**

将常用文件浮窗、剪贴板历史、同应用窗口切换、鼠标平滑滚动与远程键盘转发整合为一款轻量、低功耗的原生应用。

[![Latest Release](https://img.shields.io/github/v/release/chasonyu/handy-releases?style=flat-square&label=Latest%20Release)](https://github.com/chasonyu/handy-releases/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-14.0%2B%20(Apple%20Silicon)-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/chasonyu/handy-releases/releases)
[![Built With](https://img.shields.io/badge/Swift%206-SwiftUI%20%2B%20AppKit-F05138?style=flat-square&logo=swift&logoColor=white)](#设计理念)
[![Sparkle Updates](https://img.shields.io/badge/Updates-Sparkle%202%20(Ed25519)-2EA043?style=flat-square)](#应用内更新与安全)

[功能模块](#功能模块) · [下载与安装](#下载与安装) · [权限说明](#权限说明) · [应用内更新](#应用内更新与安全) · [常见问题](#常见问题) · [致谢与许可](#致谢与许可)

</div>

---

## 简介

**Handy** 是一款基于 Swift 6、SwiftUI 与 AppKit 打造的 macOS 原生工具集合。它把日常高频桌面效率工具收拢在统一、克制的单窗口界面中：每个模块完全独立开关，未启用的模块零常驻资源占用。

> [!NOTE]
> 本仓库（`chasonyu/handy-releases`）为 Handy 的公开分发仓库，提供正式版安装包（`DMG`）、校验文件（`SHA256SUMS`）以及 Sparkle 应用内更新所需的签名更新源（`appcast.xml`）。

### 设计理念

- **原生与低功耗**：优先采用系统原生 API，注重极低的 CPU、内存占用与后台唤醒频率；停用模块立即释放事件监听、目录观察与后台任务。
- **按需启用、边界清晰**：首次启动默认关闭所有模块，由用户自行选择开启；全局快捷键与模块设置均可在主界面集中管理。
- **本地优先、注重隐私**：剪贴板历史、配置与书签数据全部保存在本地，不启用系统画像或遥测统计，日志不记录键盘输入或剪贴板正文。
- **轻量常驻**：关闭主窗口或在应用内按 `⌘Q` 后自动隐藏 Dock 图标并转入菜单栏后台运行；可通过菜单栏随时打开设置或彻底退出。

---

## 功能模块

| 模块 | 默认快捷键 | 核心能力 | 所需权限 |
| :--- | :---: | :--- | :--- |
| **Float Finder** | `⇧⌘D` | 跨桌面 Space 与全屏应用的浮动文件浏览器，快速浏览、搜索、预览与拖放常用目录 | 目录书签授权（按文件夹） |
| **Clipboard History** | `⌥⌘C` | 本地文本、图片与文件引用历史，实时过滤、预览、合并复制与自动粘贴 | 自动粘贴需辅助功能；双击合并需输入监控 |
| **Window Switcher** | `⌥Tab` | 同应用多窗口快速切换，支持标题搜索、Space 标识、排序筛选与例外规则 | 辅助功能 + 输入监控 |
| **Mouse** | — | 双轴平滑滚动、方向反转、速度/步长/时长细调，以及按应用独立覆盖规则 | 辅助功能 + 输入监控 |
| **KeyRelay** | — | 面向远程屏幕共享会话的低延迟键盘转发，内置紧急停止与失败即停保护 | 辅助功能 + 输入监控 |

### 模块亮点

- **Float Finder（文件浮窗）**
  - 支持在任意桌面 Space、全屏应用及多显示器（优先跟随鼠标所在屏幕）快速唤出。
  - 多文件夹标签管理、图标/列表双视图、即时搜索（`⌘F`）、Quick Look 空格预览（`Space`）、固定置顶（`⌘⌥T`）以及原生拖拽与常用文件右键操作。
- **Clipboard History（剪贴板历史）**
  - 支持文本、图片与文件引用记录，提供搜索过滤、色值与图片预览、连续 `⌘C` 合并复制、历史保留期限及隐私应用忽略列表。
- **Window Switcher（同应用窗口切换）**
  - 聚焦当前应用的多个窗口，支持按标题搜索、筛选最小化/隐藏/跨 Space 窗口、自定义外观与快捷键及应用例外。
- **Mouse（鼠标平滑滚动）**
  - 独立驱动鼠标滚轮平滑与反向滚动，不影响触控板原生手感，支持按应用定制规则及横向滚动修饰键。
- **KeyRelay（屏幕共享键盘转发）**
  - 在独立线程处理事件路由，完整保留修饰键状态，遇到权限变化或异常时立即停止转发并提示用户处理。

---

## 系统要求

- **操作系统**：macOS 14.0 (Sonoma) 或更高版本
- **处理器架构**：Apple Silicon（`arm64`）

---

## 下载与安装

### 1. 下载最新版本

前往 [**Releases**](https://github.com/chasonyu/handy-releases/releases/latest) 页面下载最新版本的：

- `Handy-<version>-arm64.dmg`
- `SHA256SUMS`

### 2. 校验文件完整性（推荐）

在下载目录执行：

```sh
shasum -a 256 -c SHA256SUMS
```

确认输出为 `Handy-<version>-arm64.dmg: OK` 后再进行安装。

### 3. 安装与首次打开

1. 双击打开 `Handy-<version>-arm64.dmg`，将 **Handy.app** 拖入 `Applications`（应用程序）文件夹。
2. 从「应用程序」打开 Handy。

> [!IMPORTANT]
> **首次打开 Gatekeeper 放行说明**
>
> Handy 使用固定的免费自签名证书签名，未经过 Apple 公证。首次打开 DMG 安装的应用时，如果 macOS 弹出安全拦截提示：
> 1. 在提示窗口点击 **完成** 或 **好**。
> 2. 打开 **系统设置 → 隐私与安全性**，在页面下方找到 Handy 被阻止的提示，点击 **仍要打开** 并确认。
>
> 请勿通过关闭系统全局 Gatekeeper 来绕过安全检查。后续通过应用内 Sparkle 更新沿用同一签名证书，无需重复放行。

---

## 权限说明

Handy **首次启动不会主动弹窗索要系统权限**，仅在启用需要系统级能力的模块时由用户按需授权：

- **辅助功能（Accessibility）**：用于 Window Switcher、Mouse、KeyRelay 以及 Clipboard History 的自动粘贴。
- **输入监控（Input Monitoring）**：用于 Window Switcher、Mouse、KeyRelay 以及 Clipboard History 的合并复制手势。
- **登录时启动**：默认关闭，可在 **通用设置** 中按需开启。

---

## 应用内更新与安全

Handy 内置 **Sparkle 2** 更新机制，提供透明可控的升级体验：

- **检查方式**：支持每 24 小时自动检查更新（可在 **通用设置 → 关于** 关闭），也可随时在菜单栏或设置页手动点击 **检查更新…**。
- **更新策略**：仅在发现新版本时提示用户确认，不启用静默自动安装，也不上报任何系统画像数据。
- **双重签名校验**：
  - 更新源 `appcast.xml` 与 `DMG` 安装包均通过内置 **Ed25519** 公钥在解压前强制验签；
  - 应用二进制使用固定自签名证书，确保跨版本升级时维持稳定的应用签名身份与系统权限授权。
- **公开更新源**：
  ```text
  https://github.com/chasonyu/handy-releases/releases/latest/download/appcast.xml
  ```

---

## 常见问题

<details>
<summary><strong>Q: 授权了辅助功能或输入监控后，模块仍提示未生效或无法监听事件？</strong></summary>

1. 先通过顶部菜单栏选择 **退出 Handy**（不要仅关闭窗口或按 `⌘Q`），再重新启动应用。
2. 如果你曾从不同签名版本（例如本地开发版）覆盖安装过正式版，系统设置里的旧授权指纹会失效：请在 **系统设置 → 隐私与安全性 → 辅助功能 / 输入监控** 中选中旧的 Handy 点击左下角 **`-`** 移除，重新点 **`+`** 添加 `/Applications/Handy.app`，或在终端执行：
   ```sh
   tccutil reset All com.chason.handy
   ```
   然后重新勾选权限并从菜单栏彻底退出重启 Handy。

</details>

<details>
<summary><strong>Q: 开启 Mouse 平滑滚动前需要注意什么？</strong></summary>

如果本机同时运行着 [Mos](https://github.com/Caldis/Mos) 或其他鼠标滚轮平滑工具，请先退出它们再开启 Handy 的 Mouse 模块，避免对同一滚轮事件进行双重处理。

</details>

<details>
<summary><strong>Q: 通过应用内更新升级到新版本后，需要重新授予系统权限吗？</strong></summary>

正式发布包均使用同一固定签名证书构建，正常情况下通过 Sparkle 应用内升级会直接保留已授予的辅助功能与输入监控权限。

</details>

<details>
<summary><strong>Q: 按 <code>⌘Q</code> 后应用为什么还在菜单栏？</strong></summary>

Handy 在关闭主窗口或按 `⌘Q` 后会隐藏窗口和 Dock 图标并保持已启用的后台模块继续运行。如需完全退出进程，请点击顶部菜单栏 Handy 图标并选择 **退出 Handy**。

</details>

---

## 致谢与许可

Handy 的部分能力在设计与实现上参考或使用了以下优秀开源项目，完整许可证文本随每次发布的 `DMG` 附带在 `Licenses/` 目录中：

| 项目 | 用途 / 参考范围 | 许可证 |
| :--- | :--- | :--- |
| [Sparkle](https://github.com/sparkle-project/Sparkle) | 应用内签名更新框架 | MIT |
| [AltTab](https://github.com/lwouis/alt-tab-macos) | 窗口枚举、焦点与多 Space 切换机制参考 | GPL-3.0 |
| [Mos](https://github.com/Caldis/Mos) | 鼠标滚轮平滑算法与事件处理参考（仅个人非商业用途） | CC BY-NC 4.0 |
| MacKeyRelay | 远程屏幕共享键盘事件路由语义参考 | MIT |
