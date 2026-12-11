<div align="center">

🌐 **简体中文** · [English](./README.en.md)

# qq-chime

### 让 AI 的每一个「等你」和「做完了」，都真的被你听见
**Audible feedback for AI coding agents — approval vs. done, two distinct sounds.**

**等你确认 · 滴滴滴** &nbsp;·&nbsp; **任务完成 · 咳咳** &nbsp;·&nbsp; **每事件独立音效** &nbsp;·&nbsp; **一句命令切换**

[![Codex Skill](https://img.shields.io/badge/Codex-skill-111111?style=flat-square&logo=openai&logoColor=white)](./SKILL.md)
[![POSIX sh](https://img.shields.io/badge/shell-POSIX%20sh-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](./qq_chime)
[![macOS afplay](https://img.shields.io/badge/macOS-afplay%20built--in-000000?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![Zero Deps](https://img.shields.io/badge/deps-zero-D96B43?style=flat-square)](#how-it-works)
[![Sounds Bundled](https://img.shields.io/badge/sounds-2%20bundled-9B3B48?style=flat-square)](./qq-ke-ke.mp3)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**你在另一个窗口写代码，AI 在这边等你点「批准」。** 你可能十分钟后才发现它已经停了。<br>
qq-chime 把这件事变简单：需要你确认时响「滴滴滴」，任务完成时响「咳咳」——两个事件、两种声音，闭着眼也知道该不该切窗口。<br>
音效随仓库自带，纯 shell 零依赖，装一次就能让 Codex 和 WorkBuddy 都开口。

[为什么是 qq-chime](#why) · [核心能力](#features) · [30 秒安装](#quick-start) · [工作原理](#how-it-works)

<sub>macOS 内置 afplay 播放 · 无需联网 · 不含任何 API Key</sub>

</div>

---

> **EN** — qq-chime is a tiny POSIX-shell skill that plays a distinct sound when your AI coding agent needs your approval and another when it finishes. Two early-QQ notification sounds are bundled; Codex fires it automatically through the `notify` hook and WorkBuddy calls it from a memory rule. Zero dependencies, no network, no keys.

<a id="why"></a>

## 😮‍💨 为什么是 qq-chime？ / Why qq-chime?

AI 编程助手最大的隐性成本不是「写错代码」，而是**你不知道它停下了**：

| 没有提示音的世界 | qq-chime 的解法 |
| --- | --- |
| **等你批准，你却不知道**：Codex 弹出一个确认框，然后安静地等你，你却在开会。 | **专属等待音**：需要确认 / 批准 / 选择时响「滴滴滴」，凭声音就知道该回来了。 |
| **做完了，你还在刷网页**：任务早已结束，你却以为它在跑。 | **专属完成音**：任务完成时响「咳咳」，你立刻知道可以验收了。 |
| **一个提示音打天下**：完成和待确认用同一个声音，还得切窗口确认到底哪种。 | **每事件独立音效**：`approval` 与 `turn` 各自选声音，永远不会混淆。 |
| **改个音效要动配置**：换声音得回去改脚本或改 Codex 的 toml。 | **一句命令切换**：`qq_chime set approval|turn|all <文件名>`，即时生效，两端同步。 |
| **配置散落各处**：Codex 一套、助手一套，各响各的。 | **一份脚本、一份音效指针**：Codex 与 WorkBuddy 调同一个脚本、读同一份 `sound_*` 文件。 |

qq-chime 不试图替你做决策，它只保证一件事：**当 AI 需要你或完成了，你的耳朵会先知道。**

---

<a id="features"></a>

## ✨ 核心能力 / What it does

### 1) 🎧 双事件、双音效，互不打扰

- **`approval-requested`** → 默认播放 `滴滴滴声音.mp3`，对应「需要你确认 / 批准 / 选择」。
- **`turn-ended`** → 默认播放 `qq-ke-ke.mp3`，对应「任务完成」。
- **无参数或未知参数** 时按「等待批准」处理，误调用也不会静默失败。
- 两款默认音效**直接随仓库提供**，克隆下来就能装，不用先去找音频。

### 2) ⚙️ Codex 全自动，不靠助手自觉

Codex 的 `notify` 是一个**扁平字符串数组**，按 `[命令, 事件]` 成对解析。qq-chime 按这个约定登记两次，同一个脚本响应两个事件：

```toml
notify = [
  "<你原有的 computer-use 通知命令>", "turn-ended",
  "/Users/<你的用户名>/.local/bin/qq_chime", "approval-requested",
  "/Users/<你的用户名>/.local/bin/qq_chime", "turn-ended",
]
```

改完用 `python3 -c "import tomllib; tomllib.load(open('...','rb'))"` 验证一次 TOML 可解析，再重启 Codex。

### 3) 🤝 WorkBuddy 手动触发，写进长期记忆

在 `~/.workbuddy/MEMORY.md` 里补一条规则，助手就会在每次需要你确认前调 `qq_chime approval-requested`、任务完成时调 `qq_chime turn-ended`。规则是自然语言，随你改。

### 4) 🔁 音效库：丢进去、切过来

- 把任意 `mp3 / wav / aiff / m4a / caf / ogg` 丢进 `~/.local/share/sounds/`。
- `qq_chime list` 列出所有可用音效与当前各事件选用。
- `qq_chime set approval <文件名>` / `set turn <文件名>` / `set all <文件名>` 三档切换。
- 指针存在 `~/.local/share/sounds/sound_approval` 与 `sound_turn`（内容就是文件名）；删掉指针文件即回退到内置默认。

### 5) 🪶 纯 POSIX shell，零依赖

2,482 字节的单文件脚本，只依赖 macOS 自带的 `afplay`。没有包管理器、没有虚拟环境、没有后台常驻进程、不发任何网络请求。

---

<a id="quick-start"></a>

## ⚡ 30 秒安装 / Quick start

### 一键装好（推荐顺序）

```bash
# 1. 克隆仓库
git clone https://github.com/Melinda-Mel/qq-chime-skill.git
cd qq-chime-skill

# 2. 脚本装进 PATH
mkdir -p ~/.local/bin
cp qq_chime ~/.local/bin/qq_chime
chmod +x ~/.local/bin/qq_chime

# 3. 音效放进统一目录（仓库已自带这两款）
mkdir -p ~/.local/share/sounds
cp qq-ke-ke.mp3 滴滴滴声音.mp3 ~/.local/share/sounds/

# 4. 设置各事件选用的音效
printf '%s' "滴滴滴声音.mp3" > ~/.local/share/sounds/sound_approval
printf '%s' "qq-ke-ke.mp3"   > ~/.local/share/sounds/sound_turn

# 5. 先手动验一声
qq_chime approval-requested
qq_chime turn-ended
```

`qq_chime` 直接从 `~/.local/share/sounds/` 读音效，不依赖仓库目录，装完可以把克隆下来的仓库删掉。

### 接上 Codex（全自动）

编辑 `~/.codex/config.toml` 的 `notify`，在数组里追加两组 `[脚本, 事件]`（保留你原有的条目）：

```toml
notify = [
  "<你原有的 computer-use 通知命令>", "turn-ended",
  "/Users/<你的用户名>/.local/bin/qq_chime", "approval-requested",
  "/Users/<你的用户名>/.local/bin/qq_chime", "turn-ended",
]
```

```bash
# 验证 TOML 仍可解析（Python 3.11+ 需要 tomllib）
python3 -c "import tomllib; tomllib.load(open('/Users/<你的用户名>/.codex/config.toml','rb'))"
```

重启 Codex 后，等批准与任务完成都会自动响。

### 接上 WorkBuddy（助手手动）

在 `~/.workbuddy/MEMORY.md` 补一条规则，例如：

```text
- 每次需要用户确认 / 批准前，调用 `bash ~/.local/bin/qq_chime approval-requested`。
- 每次任务完成时，调用 `bash ~/.local/bin/qq_chime turn-ended`。
```

### 常用命令

```bash
qq_chime approval-requested      # 播放"等待批准"音效（Codex 等批准时自动跑这条）
qq_chime turn-ended              # 播放"任务完成"音效（Codex 完成时自动跑这条）
qq_chime list                    # 列出可用音效 + 当前各事件选用
qq_chime set approval <文件名>   # 改"等待批准"音效
qq_chime set turn <文件名>       # 改"任务完成"音效
qq_chime set all <文件名>        # 两个事件统一用同一个
```

切换**即时生效**：Codex 与 WorkBuddy 调的是同一个脚本、读的是同一份音效指针。想让两个事件响同一声，一条 `set all` 就够。

### 换掉默认音效

```bash
cp ~/Downloads/你的声音.m4a ~/.local/share/sounds/
qq_chime list                    # 确认文件已被识别
qq_chime set approval 你的声音.m4a
```

---

<a id="how-it-works"></a>

## 🛠️ 工作原理 / Under the hood

```text
┌────────────────────────── 触发端  ──────────────────────────┐
│  Codex（~/.codex/config.toml 的 notify 钩子）                │
│    ├─ approval-requested ──┐                                │
│    └─ turn-ended ──────────┤                                │
│  WorkBuddy（~/.workbuddy/MEMORY.md 规则）                    │
│    ├─ approval-requested ──┤                                │
│    └─ turn-ended ──────────┘                                │
└──────────────────────────────┬──────────────────────────────┘
                               │  /Users/<你>/.local/bin/qq_chime <event>
                               ▼
┌────────────────────────  qq_chime（POSIX sh）  ──────────────┐
│  approval-requested → sound_for approval                    │
│  turn-ended         → sound_for turn                        │
│  list / set ...     → 管理音效指针                          │
│                                                             │
│  sound_for: 读 ~/.local/share/sounds/sound_<event>          │
│             └─ 内容为空 / 文件不存在 → 回退内置默认           │
└──────────────────────────────┬──────────────────────────────┘
                               │  afplay <完整路径>
                               ▼
                    ~/.local/share/sounds/*.mp3
```

**为什么是「指针文件」而不是把音效写进脚本？** 这样切换音效只是改一个纯文本文件，不需要改脚本、不需要动 Codex 配置、也不需要重启任何服务。Codex 与 WorkBuddy 两端天然共享同一份状态。

**回退机制**：`sound_for` 会先读指针文件；文件不存在、内容为空、或指向的音频已被删除，都会自动回退到内置默认值，不会静默无声。

<a id="requirements"></a>

### 前置要求

- **macOS**：播放走系统自带的 `afplay`，无需额外安装。
- **POSIX shell**：脚本用 `#!/bin/sh`，在 `dash` / `bash` / `zsh` 下都能跑。
- 验证 TOML 的那一步需要 **Python 3.11+**（`tomllib` 为内置模块）；没装也可以跳过，直接用 Codex 跑一遍确认。

---

## 📁 目录结构 / Repository layout

```text
qq-chime-skill/
├── qq_chime              # 主脚本：播放 / list / set，纯 POSIX sh
├── qq-ke-ke.mp3          # 默认"任务完成"音效（原版 QQ 咳咳）
├── 滴滴滴声音.mp3         # 默认"等待批准"音效
├── SKILL.md              # Codex / WorkBuddy 的 Skill 定义与路由判断
├── README.md             # 简体中文说明（本文件）
├── README.en.md          # English README
└── LICENSE               # MIT
```

运行时产生的文件都在你的 home 目录下，与仓库无关：

```text
~/.local/bin/qq_chime                         # 被调用的可执行脚本
~/.local/share/sounds/sound_approval          # "等待批准"当前音效文件名
~/.local/share/sounds/sound_turn              # "任务完成"当前音效文件名
~/.local/share/sounds/<你的音效>.mp3          # 音效库本体
```

---

## 🔒 安全与隐私 / Security & privacy

- **零网络请求**：脚本只做「读文本文件 + 调 `afplay`」两件事，不访问互联网、不上报任何数据。
- **零凭据**：仓库不含任何 API Key、Token 或账号信息，你也不需要提供任何密钥。
- **零后台进程**：没有守护进程、没有 launchd、没有开机自启；只有被触发时才执行一次。
- **零权限提升**：不需要 `sudo`，只写入你自己 home 目录下的两个路径。
- **音效文件即数据**：只有你自己丢进 `~/.local/share/sounds/` 的音频会被播放，脚本不会扫描或上传其他目录。

> ⚠️ 本仓库自带的 `qq-ke-ke.mp3` 与 `滴滴滴声音.mp3` 是早期 QQ 的通知音效，仅作为「默认值」随附。若要用于公开分发或商业场景，请自行确认音频素材的授权情况；换成自有音效只需一条 `qq_chime set`。

---

## 🤝 贡献 / Contributing

欢迎 Issue 与 PR：

- **新事件**：想加「出错」「等待用户输入」之外的第三类提醒？在脚本的 `case` 里加分支，并同步 `SKILL.md` 的路由判断。
- **跨平台**：目前播放依赖 macOS 的 `afplay`。Linux（`paplay` / `aplay`）与 Windows 的适配是很好的 PR 方向。
- **新音效**：欢迎把你觉得最好用的提示音提上来，让默认值更好听。
- 如果 qq-chime 让你少等了十分钟，点一个 ⭐️ 会让下一个人更容易找到它。

## 📄 License

[MIT](./LICENSE) © qq-chime contributors

<div align="center">
<sub>QQ 是腾讯公司的商标。本项目仅复刻早期 QQ 的提示音作为默认素材，与腾讯无任何关联。</sub>
<br><br>
<sub>Made for people who Alt-Tab too much.</sub>
</div>
