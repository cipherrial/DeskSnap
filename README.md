<div align="center">

<img src="assets/app-icon.png" alt="DeskSnap Logo" width="124" height="124" />

# DeskSnap

**macOS 原生桌面工作区快照工具**

像虚拟机快照一样管理你的桌面工作现场——一键捕获、一键收起、一键原样恢复。

<p>
  <a href="https://github.com/cipherrial/DeskSnap/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.0.0_DMG-2563EB?style=for-the-badge&logo=apple&logoColor=white" alt="Download DeskSnap v1.0.0 DMG" />
  </a>
  <img src="https://img.shields.io/badge/macOS-14.0%2B_(Apple_Silicon)-1F2937?style=for-the-badge&logo=macos&logoColor=white" alt="macOS 14.0+ Apple Silicon" />
  <img src="https://img.shields.io/badge/Native-SwiftUI_%2B_AppKit-0F766E?style=for-the-badge&logo=swift&logoColor=white" alt="Native SwiftUI + AppKit" />
  <img src="https://img.shields.io/badge/Idle_CPU-≈_0%25-16A34A?style=for-the-badge" alt="Zero Idle CPU" />
</p>

<p>
  <a href="https://github.com/cipherrial/DeskSnap/releases/latest/download/DeskSnap-1.0.0-macos-arm64.dmg"><strong>立即下载 DMG (2.4 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="#核心特性">核心特性</a>
  &nbsp;·&nbsp;
  <a href="#原生适配应用">适配应用</a>
  &nbsp;·&nbsp;
  <a href="#安装与权限指引">安装指引</a>
  &nbsp;·&nbsp;
  <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cipherrial/DeskSnap/issues">反馈建议</a>
</p>

<br />

<img src="assets/hero.png" alt="DeskSnap macOS Preview" width="100%" />

</div>

---

## 为什么做 DeskSnap？

同时推进多个项目时，桌面很快就会被十几个浏览器标签页、几个访达/QSpace 文件夹、多个代码编辑器窗口、PDF 与 Office 文档堆满。切换任务时手动一个个关掉太耗时，不关又极其消耗内存和注意力。

**DeskSnap** 专为 macOS 打造，把每一个项目的网页、文件夹、代码工程、文档与终端目录打包成一份**可随时展开与收起的桌面快照**——甚至连每个窗口在单屏或多显示器上的位置与大小都能原样还原。

---

## 核心特性

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 精细到单窗口与单标签的捕获</h3>
      <p>按下 <code>⌘⇧S</code> 即可极速扫描当前桌面，以可折叠的<strong>「软件 → 窗口 → 标签页」</strong>树形视图呈现。例如打开了 3 个访达窗口或 5 个网页，只需自由勾选属于当前项目的部分加入快照。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🧹 三种关闭模式 + 多窗口防误杀</h3>
      <p>支持<strong>单纯隐藏窗口</strong>、<strong>关闭窗口但不退出软件</strong>、<strong>直接退出软件 (⌘Q)</strong> 三种收起方式。选择退出软件时，若检测到还有工作区之外的窗口/标签，会自动弹窗列表让你逐个决定并支持按软件记住默认策略。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🪟 一键恢复 + 窗口排版自动还原</h3>
      <p>一键打开工作区时，已打开的窗口直接唤回不重复创建；关闭的网页、项目、文档与终端自动批量恢复，并还原捕获时的窗口位置与尺寸（拔插外接显示器时自动防越界回落主屏）。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🪶 原生磨砂质感，零后台轮询</h3>
      <p>纯原生 macOS AppKit / SwiftUI 打造，空载 CPU ≈ 0%，关闭主窗口自动释放缓存。支持菜单栏常驻、程序坞显示或<strong>双隐藏静默模式</strong>，自定义全局快捷键与开机自启动。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📂 虚拟项目资料区与快速管理</h3>
      <p>支持直接从访达或 QSpace Pro 拖拽任意分散的文件、文件夹或网页链接到工作区；支持侧边栏右键/双击原位重命名、一键切换工作区与常驻软件白名单。</p>
    </td>
    <td width="50%" valign="top">
      <h3>🔒 100% 本地离线，隐私零上传</h3>
      <p>不联网、无账号体系、无遥测统计。所有工作区快照与偏好设置仅以可读 JSON 存储在本地，随时可备份、迁移或彻底删除。</p>
    </td>
  </tr>
</table>

---

## 原生适配应用

| 类别 | 已深度适配应用 | 核心能力 |
| :--- | :--- | :--- |
| **浏览器** | Google Chrome、Safari、Edge、Brave、Chromium、Arc、**Cra**、**豆包**、Dia、Comet、Vivaldi、Opera（支持 `.sdef` 自动发现） | 按多窗口分组捕获活跃标签页（Cra / Arc 自动排除侧边栏书签与固定页），恢复时按原窗口成组打开，关闭时仅精准关闭工作区对应标签 |
| **文件管理器** | 访达 (Finder)、**QSpace Pro** | 捕获与恢复所有文件夹路径（QSpace Pro 支持多窗格、多标签与远程路径），支持精准关闭单个标签或窗口 |
| **代码编辑器 / IDE** | VS Code、**VS Code - Insiders**、Cursor、Windsurf、VSCodium、**Antigravity**、PyCharm / JetBrains | 捕获项目目录与 `.code-workspace`，恢复时保留编辑器内置状态与窗口排版，优雅关闭对应项目窗口 |
| **文档与笔记** | **WPS Office**（含多标签与云文档）、**PDF Expert**（全量多标签）、预览、Word / Excel / PowerPoint、Typora、Pages / Numbers / Keynote、TeXShop、Obsidian | 精准捕获全部已打开文档标签页与路径，批量恢复打开（WPS 云文档支持原生 `ksoqing://` 直连），PDF Expert 关闭全部标签后自动收起空白主页窗 |
| **终端** | iTerm2、系统终端 (Terminal) | 捕获各会话当前工作目录（`cwd`），恢复时自动切回原工作目录 |
| **通用应用** | 任意常规 macOS 应用 | 按独立窗口枚举、勾选、隐藏、关闭与 Reopen 唤回 |

---

## 安装与权限指引

### 1. 下载与安装

1. 前往 [**Releases 页面**](https://github.com/cipherrial/DeskSnap/releases/latest) 下载最新的 `DeskSnap-1.0.0-macos-arm64.dmg`（或点击上方一键下载按钮）；
2. 双击打开 `.dmg`，将 **`DeskSnap.app`** 拖入 **`Applications`（应用程序）** 文件夹；
3. 由于本软件采用本地自签名分发（未使用付费 Apple Developer 公证），首次打开若系统提示 **「无法验证开发者」** 或 **「已损坏，无法打开」**，请打开「终端」执行一次以下命令即可正常启动：

```bash
xattr -cr /Applications/DeskSnap.app
```

> **系统要求**：macOS 14.0 (Sonoma) 及以上，Apple Silicon（M1 / M2 / M3 / M4 系列）。

### 2. 推荐开启的系统权限

启动 DeskSnap 后，进入 **设置 → 系统权限** 即可一键直达对应开关：

| 权限 | 是否必需 | 用途说明 |
| :--- | :---: | :--- |
| **辅助功能 (Accessibility)** | 推荐开启 | 用于识别多标签文档、按单窗口/单标签精准关闭，以及还原窗口位置与大小 |
| **自动化 (Automation)** | 按需弹窗 | 首次操作浏览器、访达、QSpace Pro、终端或 Office 时系统自动弹窗，点「允许」即可 |
| **应用数据 / 完全磁盘访问** | 可选 | 仅在需要一键恢复未缓存到本地的 **WPS 云文档** 时开启（用于读取 WPS 原生云文档 ID） |

---

## 常见问题

<details>
<summary><strong>1. 首次打开提示「DeskSnap 已损坏，无法打开」怎么办？</strong></summary>
<br />
这是 macOS Gatekeeper 对未经过 Apple 付费公证的独立开发者软件的默认拦截提示，并非文件损坏。将 <code>DeskSnap.app</code> 拖入 <code>/Applications</code> 后，在终端执行一次：

```bash
xattr -cr /Applications/DeskSnap.app
```
即可消除隔离属性并正常启动。您也可以对比 Release 页面提供的 <code>.sha256</code> 文件校验安装包完整性。
</details>

<details>
<summary><strong>2. 升级覆盖新版 DeskSnap 后，辅助功能失效了怎么办？</strong></summary>
<br />
由于采用自签名打包，每次更新版本后二进制签名哈希会变化。请前往 <strong>系统设置 → 隐私与安全性 → 辅助功能</strong>，将 <code>DeskSnap</code> 的开关<strong>关一下再重新打开</strong>即可立即恢复。
</details>

<details>
<summary><strong>3. 双隐藏静默模式下，如何重新唤出 DeskSnap？</strong></summary>
<br />
当同时隐藏菜单栏图标与程序坞图标时，DeskSnap 会强制保持全局快捷键启用（默认 <code>⌥⌘D</code>，可在设置中自由更改）。随时按下快捷键，或通过聚焦搜索（Spotlight）搜索并打开 <code>DeskSnap</code> 即可立刻唤出主窗口。
</details>

<details>
<summary><strong>4. 我的工作区数据保存在哪里？如何卸载？</strong></summary>
<br />
所有工作区快照与设置均以本地 JSON 保存于：<code>~/Library/Application Support/DeskSnap/workspaces.json</code>。<br />
如需完全卸载：先在设置中关闭「开机自启动」，退出软件后将 <code>/Applications/DeskSnap.app</code> 移入废纸篓，再按需删除上述数据目录即可。
</details>

---

## 版本记录

完整更新日志请查看 [CHANGELOG.md](CHANGELOG.md) 或 [GitHub Releases](https://github.com/cipherrial/DeskSnap/releases)。

---

<div align="center">

如有问题、适配需求或功能建议，欢迎提交 [GitHub Issue](https://github.com/cipherrial/DeskSnap/issues)。

<sub>Copyright © 2026 Cipherrial. All Rights Reserved. 本仓库仅用于分发 DeskSnap 预编译安装包与文档，不包含源代码。</sub>

</div>
