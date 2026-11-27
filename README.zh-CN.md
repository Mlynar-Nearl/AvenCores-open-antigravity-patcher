# 🔑 Open AG Patcher

<p align="center">
  <a href="README.md">Русский</a> | <a href="README.en.md">English</a> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge" alt="GPL-3.0 License"></a>
</p>

开源补丁工具，适用于 **Antigravity 2.0**、**Antigravity IDE**、**Antigravity CLI（`agy`）** 以及 **Google Antigravity VS Code 扩展**：无需 VPN、无需更改 Google 账号地区即可解除区域限制。是付费工具"Antigravity IDE 免 VPN"的开源替代。

> 本文档为简体中文版 README。俄文原版（[README.md](README.md)）仍是最详尽的参考；本文档涵盖安装、使用与补丁原理所需的全部内容，包括新增的 CLI 1.5.x 双 gate 支持。

## ⚠️ 补丁能修什么、不能修什么

补丁工具只修改**本地文件**，Google API 的服务端判定不在其能力范围内：

| 报错 | 原因 | 补丁能解决吗 |
|---|---|---|
| `Eligibility Check` 界面 / `Account ineligible` / `Eligibility check failed:` | 客户端本地的资格检查 | ✅ 能——这正是补丁移除的对象 |
| HTTP 400 `User location is not supported for the API use` | Google 判定位置（IP/会话）不受支持 | ⚠️ 部分——IDE 补丁绕过 `isGoogleInternal`；仍可能需要受支持地区的出口 IP 或换账号 |
| HTTP 403 `SUBSCRIPTION_REQUIRED` / `You do not have a valid license (#3501)` / `Agent execution terminated due to error` | Google 侧的账号许可/权益状态 | ❌ 不能——换受支持地区的账号或购买订阅 |
| HTTP 500 `Internal error encountered` | Google 侧的账号状态 | ❌ 不能——换账号（建议受支持地区或已购订阅的账号） |
| HTTP 429 `RESOURCE_EXHAUSTED` | 本地应用数据中的配额绑定 | ⚠️ 重置应用数据目录（全新 token/配置），可选从备份恢复聊天记录——各系统完整步骤见俄文原版 |

**重要：** 即使打了补丁，流量也必须从受支持的地区出口（如代理/VPN）。补丁移除的是*客户端*检查，不是 Google *服务端*的位置/账号校验。

## 🌟 功能特性

- 自动发现 Antigravity 2.0、Antigravity IDE、Antigravity CLI（`agy`）与 Google Antigravity VS Code 扩展（标准路径 + Windows 注册表）。
- **Antigravity CLI 补丁**——按字节签名移除 `agy`/`agy.exe` Go 二进制中的"Eligibility Check"界面**和** OAuth 路径资格检查（x86-64 与 ARM64），带备份与还原。
- **Antigravity Manager 补丁**——按字节签名强制 `language_server` 后端二进制 `hasValidAuth=true`（x86-64 / ARM64）。
- **Antigravity IDE 补丁**——绕过 `main.js` 中的 `isGoogleInternal` 检查。
- **VS Code 扩展补丁**——在 `extension.js` 中注入防重复下载 guard、关闭 release 渠道变更检测，并对已下载的 `~/.gemini/bin/antigravity` 二进制应用 agy 补丁。
- 每次修改前创建备份；应用自动更新后过期备份自动刷新。
- **POSIX 原子替换二进制**（`tempfile.mkstemp` + `os.replace`）：运行中的进程不阻塞补丁，保留权限/属主，拒绝符号链接。
- macOS：修改后的 `.app` 与二进制自动 ad-hoc 重签名、移除 quarantine。
- 更新检查、彩色控制台输出、自动提权（Windows UAC，Linux/macOS 提示 sudo）。

## 🚀 使用方法

1. 关闭 Antigravity IDE / Antigravity 2.0（CLI 补丁在 POSIX 上不强制关闭 `agy`，但建议关闭）。
2. 运行补丁工具（需要时自动请求提权）：

```bash
cd source
python main.py
```

3. 在菜单中选择操作：

| 菜单项 | 说明 |
|---|---|
| **PATCH（打补丁）** | |
| `1` Antigravity IDE patch | 补丁 `main.js`（绕过区域锁） |
| `2` Antigravity 2.0 patch | 补丁 `language_server` 后端二进制 |
| `3` Antigravity CLI (agy) patch | 补丁 `agy`/`agy.exe` 二进制（资格检查双 gate） |
| `4` Antigravity VS Code Patch | 补丁 `extension.js` + `~/.gemini/bin` 二进制（需先给 Antigravity 2.0 打补丁） |
| **RESTORE（还原）** | |
| `5`–`8` | 从备份还原 IDE / 2.0 / CLI / VS Code 扩展 |
| **TOOLS（工具）** | |
| `9` Check for updates | 检查 GitHub 上的新版本 |
| `10` Open GitHub repository | 打开项目页面 |
| `11` Select custom path | 手动指定应用目录或文件 |
| `12` About program | 版本/作者信息 |
| `0` Exit | 退出 |

显式指定路径示例：

```bash
# Windows
python main.py "C:\Users\<用户名>\AppData\Local\agy\bin\agy.exe"
# Linux
python main.py /usr/local/bin/agy
python main.py ~/.local/bin/agy
# macOS
python3 main.py /Applications/Antigravity.app
python3 main.py /usr/local/bin/agy
```

### macOS 注意事项

- 官方 Release 没有 macOS 预编译包——从源码运行（`python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`）或用 PyInstaller 自行构建（见俄文原版）。
- 修改 `/Applications` 内的应用需要 `sudo`；`~/Applications` 不需要。
- 修改后的 `.app` 自动 ad-hoc 重签名（`codesign --force --deep --sign -`）——否则启用 Hardened Runtime 的 Electron 应用无法启动。需要 Xcode Command Line Tools。
- 遇到 `Operation not permitted`：给终端授予"完全磁盘访问权限"，或执行 `sudo xattr -rd com.apple.quarantine <应用>`。

## ❓ 具体改了什么

### Antigravity IDE（`main.js`）

`resetIsTierGCPTos(),this.XXX.isGoogleInternal` → `resetIsTierGCPTos(),true`——无条件激活内部访问路径。补丁后自动清理 VS Code 缓存目录（`CachedData`、`Code Cache/js`），强制 IDE 重新编译已修补的 JS。可通过 `main.js.bak` 还原。

### Antigravity Manager（`language_server`）

对编译后的后端二进制按字节签名打补丁：
- **x86-64：** `cmp byte ptr [rax+8], 0` → `mov byte ptr [rax+8], 1` + NOP（`c6 40 08 01 90 90`）。
- **ARM64：** `ldrb w3,[x0,#8]; tbz w3,#0,skip` → `mov w3,#1; strb w3,[x0,#8]`（`23 00 80 52 03 20 00 39`）。

`hasValidAuth` 被强制为 `true`。通过 **RESTORE → `6`** 还原。

### Antigravity CLI（`agy`）——x64 双 gate 补丁（CLI 1.5.x）

`agy` 是编译后的 Go 二进制，因此补丁在**机器码层面**按唯一字节签名进行。从 CLI 1.5.x 起，x64 构建中资格检查被编译了**两处**——只补一处，另一处仍会拦截。补丁工具会应用**所有**命中的 gate：

#### Gate 1 —— "Eligibility Check" 界面（`IneligibilityFromResult`）

```asm
test rax, rax              ; 48 85 c0            ; auth 结果 == nil?
je   eligible              ; 0f 84 xx xx xx xx   ; nil → 合格
cmp byte ptr [rax+8], 0    ; 80 78 08 00         ; 资格标志位
jne  eligible              ; 0f 85 xx xx xx xx   ; 标志 != 0 → 合格
call failure_builder       ; e8 xx xx xx xx      ; 不合格：构造错误
```

修复：把 `cmp byte ptr [rax+8],0` 替换为 `test rax,rax` + `NOP`（`48 85 c0 90`，签名偏移 +9）。此处 `rax` 保证非零，后续 `jne` 必然走"合格"分支。

ARM64 变体由专用 gate 覆盖（经典/macOS 尾部的 `w1`、CLI 1.2.7+ 重编译后的 `w2` 内联屏幕检查与 `w4` helper 检查）；`MultiGate.resolve_all` 会修补**每一个**命中位点。完整 ARM64 指令序列见俄文原版。

#### Gate 2 —— OAuth 路径 "Account ineligible"（`handleAuthResult.func1`，x64，CLI 1.5.x）

Gate 1 关掉了界面，但对话仍被拦截，日志（`server_oauth.go`、`printmode.go`）中出现 `Account ineligible` / `Eligibility check failed:`。第二道 gate 通过 `Account ineligible: %s` 字符串的交叉引用定位（配方见 `test-agy/AGENTS.md`），在 linux-x64 1.5.18 中恰好命中 1 处：

```asm
test rax, rax              ; 48 85 c0            ; auth 结果 == nil?
jne  err_path              ; 0f 85 xx xx xx xx   ; != nil → 不合格
test rcx, rcx              ; 48 85 c9            ; IneligibleInfo == nil?
je   eligible              ; 0f 84 xx xx xx xx   ; nil → 合格
cmp byte ptr [rcx+8], 0    ; 80 79 08 00         ; "不拦截"标志位
jne  eligible              ; 0f 85 xx xx xx xx   ; 标志 != 0 → 合格
; 不合格：构造错误
```

修复：把 `cmp byte ptr [rcx+8],0` 替换为 `test rcx,rcx` + `NOP`（`48 85 c9 90`，签名偏移 +18）。经过 `je` 后 `rcx` 保证非零，`jne` 必然走"合格"分支。

已在 1.5.18（linux-x64）端到端验证：`agy --print` 正常回复；与原版二进制的总差异为 **8 字节**（每道 gate 各 4 字节）。

> **CLI 自动更新：** `agy` 默认后台自更新，会覆盖补丁。请带 `AGY_CLI_DISABLE_AUTO_UPDATE=1` 启动，手动更新后重新打补丁。若新构建重编译了检查（签名失配），按 `test-agy/AGENTS.md` 中的新 gate 查找配方适配。

#### 通用步骤与安全性

- 写入前创建备份 `agy.agybak` / `agy.exe.agybak`；过期备份（应用已自更新）自动刷新。
- POSIX 写入为原子操作（临时文件 + `fsync` + `os.replace`），保留权限/属主；运行中的 `agy` 不阻塞补丁。Windows 直接原位写入。macOS 二进制 ad-hoc 重签名。
- 签名未命中（未知/不支持的构建）时，补丁工具**拒绝打补丁**，不做任何修改。
- 每个补丁写入前校验：偏移非负、不越界、不改变文件大小。拒绝符号链接。
- 同一签名多次命中（Go 可能复制函数）时全部修补。
- 通过 **RESTORE → `7`** 还原。

### Google Antigravity VS Code 扩展

> 需要先安装 Antigravity 2.0 **并打好补丁**（`PATCH → 2`）。

对 `extension.js` 的两处修改：
1. **防重复下载 guard**——在 `[INSTALL] Checking Antigravity releases...` 之后注入代码块，发现已下载的二进制立即返回其路径，跳过版本检查与重新下载。
2. **关闭渠道变更检测**——`const isChannelChanged = false;`，防止扩展强制重新下载覆盖已修补的二进制。

随后对已下载的 `~/.gemini/bin/antigravity`（或 `agy`）二进制应用 agy 补丁。备份：`extension.js.vscodebak`；通过 **RESTORE → `8`** 还原；补丁后需重载 VS Code 窗口。

## ⚙️ 环境要求

- Python 3.x；依赖：`packaging`
- Windows（注册表发现 + UAC）、Linux（`dpkg`/`rpm`/`package.json` 版本检测、sudo）、macOS（`package.json`、Xcode CLT 的 ad-hoc codesign）
- 最低版本：Antigravity 2.0 `2.5.0`、Antigravity IDE `2.1.1`
- CLI gate 已验证平台：x64 Windows / Intel macOS / **Linux x64 1.5.18（双 gate 端到端）**；ARM64 Apple Silicon macOS（含 1.2.7+ 重编译形态）

## 🛠️ 构建

```bash
cd source
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# Windows
pyinstaller --onefile --uac-admin --icon=icon.ico --name="Open_AG_Patcher_Windows" --noupx --clean --version-file=version.txt main.py
# Linux
pyinstaller --onefile --icon=icon.ico --name="Open_AG_Patcher_Linux" --hidden-import=packaging --hidden-import=packaging.version --hidden-import=packaging.specifiers --hidden-import=packaging.requirements main.py
# macOS (Universal2)
pyinstaller --onefile --name="Open_AG_Patcher_macOS" --target-arch universal2 --hidden-import=packaging --hidden-import=packaging.version --hidden-import=packaging.specifiers --hidden-import=packaging.requirements main.py
```

## 项目结构

- `source/main.py`——入口（权限检查 + CLI 启动）
- `source/patcher/`——模块化补丁核心：
  - `cli.py`——控制台菜单；`constants.py`——版本/正则
  - `utils/`——控制台颜色、管理员权限、文件哈希、原子二进制替换（`atomic.py`）
  - `ide/`——Antigravity IDE（`main.js`）发现与补丁
  - `agy/`——Antigravity CLI（`agy`）字节签名补丁（x64 Gate 1 + Gate 2、ARM64 gates）
  - `manager/`——Antigravity Manager（`language_server`）补丁
  - `vscode/`——VS Code 扩展（`extension.js`）+ `~/.gemini/bin` 二进制补丁
- `test-agy/`——发布版兼容性测试 + `AGENTS.md` 新构建 gate 查找配方

# 📜 许可证与署名

GPL-3.0——全文见 [`LICENSE`](LICENSE)。本项目部分改动基于 [eligibility-antigravity-patcher](https://github.com/QNIX-Dev/eligibility-antigravity-patcher)（MIT），集成时保留署名。

---
# 💰 支持作者
+ **SBER**: `2202 2050 1464 4675`
