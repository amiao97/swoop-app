<p align="center">
  <img src="./assets/appicon.png" alt="Swoop Logo" width="88" height="88" />
</p>

<h1 align="center">Swoop</h1>

<p align="center">
  轻如飞燕，一举搞定（In one fell swoop）。面向开发者的 macOS 轻量效率启动器与插件工具箱。<br/>
  <strong>对标并实现 uTools 核心体验与高频工具能力，基于 Go + macOS 原生 WebView 构建，大幅节省内存、安装包仅约 8 MB。</strong>
</p>

<p align="center">
  <a href="https://github.com/amiao97/swoop-app/releases/latest"><strong>立即下载 macOS 安装包</strong></a>
  ·
  <a href="https://github.com/amiao97/swoop-app/issues">问题反馈</a>
</p>

> 本仓库为 **Swoop 官方发布与下载页**，用于分发 macOS 安装包、版本更新日志与问题反馈。

---

## 为什么选择 Swoop？

如果你喜欢 **uTools** 顺手的悬浮呼出、应用/网页快开、剪贴板自动回贴、JSON 格式化、计算稿纸和 `Cmd+D` 独立分离窗口，但又苦恼于 Electron 应用常驻占用数百 MB 内存、启动偏重——**Swoop 就是为此打造的原生轻量化替代方案**：

| 对比维度 | Swoop | 传统 Electron 启动器（如 uTools） |
| :--- | :--- | :--- |
| **底层内核** | **Go + macOS 原生 WKWebView**（无内置 Chromium） | Electron（内置完整 Chromium + Node 多进程） |
| **内存占用** | **显著更低**，常驻轻盈无感，无多进程膨胀 | 常驻通常占用数百 MB 内存 |
| **安装包体积** | **约 7.4 ~ 8.1 MB**（极速下载与启动） | 通常 100 MB 以上 |
| **核心效率能力** | 覆盖 uTools 高频核心能力 + `Cmd+D` 分离窗 + 原生菜单栏挂件 | 完整生态 |
| **隐私与纯净度** | 纯本地运行（SQLite + JSON）、免登录、零广告、零云端绑定 | 部分功能需登录或会员 |

---

## 界面预览

### 主搜索框 · 极速呼出与实时速算
无 Dock 图标，全屏应用上方原地悬浮不切桌面，支持中英文拼音/首字母搜应用、别名开网页、主框直接计算结果。

![主搜索框与速算](./assets/screenshots/01-search.png)

### 剪贴板历史 · `Cmd+1~9` 快拷与自动回贴
后台自动记录文本、图片与文件，支持隐私与密码管理器过滤、置顶保护、过期自动清理，选中回车直接回贴至原光标处。

![剪贴板历史](./assets/screenshots/02-clipboard.png)

### 计算稿纸 · 双栏实时对齐与多页签
支持中英文变量、百分比、`prev` / `sum` / `avg` 分段汇总、存储与时间单位换算，支持 `Cmd+D` 分离为独立常驻窗口。

![计算稿纸](./assets/screenshots/03-calcpad.png)

### macOS 菜单栏挂件 · 零冗余进程
复用 Swoop 进程提供独立顶部 `NSStatusItem`，支持自定义 GIF 动图 / 图片 / Emoji、多条备忘录预设、21 项本地系统状态与倒计时（含中国法定节假日动态倒计时）、CPU 联动变速与休眠/全屏节能。

![macOS 菜单栏挂件](./assets/screenshots/04-menubar-widget.png)

---

## 下载安装

前往 [Releases](https://github.com/amiao97/swoop-app/releases/latest) 页面下载对应 Mac 芯片的安装包：

| 芯片架构 | 安装包文件名 | 适用机型 |
| :--- | :--- | :--- |
| **Apple Silicon** | `Swoop-*-darwin-arm64.dmg` | M1 / M2 / M3 / M4 系列 Mac |
| **Intel** | `Swoop-*-darwin-amd64.dmg` | Intel 处理器 Mac |

### 安装步骤

1. 双击下载好的 `.dmg` 文件，将 **Swoop.app** 拖入 **Applications（应用程序）** 文件夹。
2. 由于当前安装包使用本地自签名（未经过 Apple 公证），首次打开若系统提示「已损坏」或「无法验证开发者」，在终端执行以下命令后即可正常打开：

```bash
xattr -dr com.apple.quarantine /Applications/Swoop.app
```

3. 如需使用**剪贴板自动回贴**功能，可在「系统设置 → 隐私与安全性 → 辅助功能」中勾选 Swoop（应用内也会引导跳转）。

---

## 内置核心能力一览

- **本地应用快开**：全拼 / 首字母 / 驼峰模糊检索 + 原生真实应用图标，安装卸载自动刷新。
- **网页快开**：自定义别名模糊直达常用网址，自动异步抓取站点 Favicon。
- **剪贴板历史**：文本 / 图片 / 文件全记录、应用黑名单、置顶与过期清理、`Cmd+1~9` 快拷与自动回贴。
- **JSON 格式化**：复制 JSON 后呼出自动嗅探置顶，支持格式化、压缩、转义/去转义、错误行列定位与 JSONPath 复制。
- **计算稿纸**：主框实时速算 + 双栏行对齐多页签稿纸，本地纯文本 JSON 持久化。
- **时间戳转换**：自动识别纳秒 / 微秒 / 毫秒 / 秒与日期时间，支持多时区互转与快捷复制。
- **独立分离窗口（`Cmd+D`）**：对标 uTools 窗口分离体验，任意工具视图均可独立留存并支持窗口置顶。
- **macOS 菜单栏挂件**：原生低负载顶部动图、备忘录、系统监控与法定节假日倒计时。
- **设置中心**：开机自启、主快捷键与任意插件直达快捷键录入、自定义唤醒词、剪贴板策略与一键打开数据目录（`~/Library/Application Support/swoop`）。

---

## 默认快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `Option + Space` | 呼出 / 隐藏 Swoop 主搜索框（可在设置中修改） |
| `Option + V` | 直达剪贴板历史（可在设置中修改） |
| `Cmd + D` | 将当前插件视图分离为独立常驻窗口 |
| `Cmd + 1~9` | 快速选中候选 / 剪贴板快速复制 |
| `Esc` | 清空输入 / 返回搜索框 / 隐藏窗口 |

## 问题反馈

使用中遇到问题或有功能建议，欢迎直接在 [Issues](https://github.com/amiao97/swoop-app/issues) 提交反馈。
