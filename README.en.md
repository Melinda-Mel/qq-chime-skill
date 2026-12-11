<div align="center">

🌐 [简体中文](./README.md) · **English**

# qq-chime

### Every "waiting on you" and every "all done" — actually heard.
**Audible feedback for AI coding agents — approval vs. done, two distinct sounds.**

**Approval · 滴滴滴** &nbsp;·&nbsp; **Turn ended · 咳咳** &nbsp;·&nbsp; **Per-event sounds** &nbsp;·&nbsp; **One-command switching**

[![Codex Skill](https://img.shields.io/badge/Codex-skill-111111?style=flat-square&logo=openai&logoColor=white)](./SKILL.md)
[![POSIX sh](https://img.shields.io/badge/shell-POSIX%20sh-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](./qq_chime)
[![macOS afplay](https://img.shields.io/badge/macOS-afplay%20built--in-000000?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![Zero Deps](https://img.shields.io/badge/deps-zero-D96B43?style=flat-square)](#how-it-works)
[![Sounds Bundled](https://img.shields.io/badge/sounds-2%20bundled-9B3B48?style=flat-square)](./qq-ke-ke.mp3)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**You're writing code in another window. The agent is sitting there, waiting for you to click Approve.**<br>
You find out ten minutes later. qq-chime fixes exactly that: the early-QQ "滴滴滴" when a human decision is needed, and "咳咳" when the turn is done — two events, two unmistakable sounds, so you know from across the room whether to switch back.<br>
Both sounds ship with the repo. Pure shell, zero dependencies, no network, no keys.

[Why qq-chime](#why) · [What it does](#features) · [30-second install](#quick-start) · [Under the hood](#how-it-works)

<sub>Plays through macOS built-in afplay · no internet · contains no API keys</sub>

</div>

---

> **TL;DR** — qq-chime is a ~2.5 KB POSIX-shell skill that plays one sound when your AI agent needs approval and a different one when it finishes. Codex triggers it automatically through its `notify` hook; WorkBuddy calls it from a memory rule. Sounds live in `~/.local/share/sounds/` and are selected with plain-text pointer files — switch them with one command, no config edits, no restarts.

<a id="why"></a>

## 😮‍💨 Why qq-chime?

The hidden cost of an AI coding agent isn't wrong code. It's that **you don't know when it stopped**:

| Life without a chime | How qq-chime fixes it |
| --- | --- |
| **It waits for approval, you never notice.** Codex opens a confirmation prompt and then sits there silently while you're in a meeting. | **A dedicated approval chime.** "滴滴滴" fires the moment a confirmation, approval, or choice is needed. |
| **It finished ages ago, you're still browsing.** The task ended but you think it's still running. | **A dedicated completion chime.** "咳咳" fires on turn end, so you know it's ready to review. |
| **One beep for everything.** Both events sound the same, so you still have to switch windows to check. | **Independent sounds per event.** `approval` and `turn` each pick their own track — never ambiguous. |
| **Changing the sound means editing config.** You have to touch the script or Codex's TOML. | **One-command switching.** `qq_chime set approval\|turn\|all <file>` takes effect instantly across both hosts. |
| **Two agents, two setups.** Codex has one config, the assistant has another, and they drift. | **One script, one set of pointers.** Codex and WorkBuddy call the same script and read the same `sound_*` files. |

qq-chime doesn't make decisions for you. It guarantees one thing: **when the agent needs you — or is done — your ears know first.**

---

<a id="features"></a>

## ✨ What it does

### 1) 🎧 Two events, two sounds, zero ambiguity

- **`approval-requested`** → plays `滴滴滴声音.mp3` by default; the "needs your confirmation / approval / choice" event.
- **`turn-ended`** → plays `qq-ke-ke.mp3` by default; the "task complete" event.
- **No argument or an unknown one** falls through to the approval sound, so a stray call is never silent.
- Both default tracks are **bundled in the repo** — clone and install, no audio hunting first.

### 2) ⚙️ Fully automatic in Codex

Codex's `notify` is a **flat string array** parsed as `[command, event]` pairs. qq-chime registers the same script twice, once per event:

```toml
notify = [
  "<your existing computer-use notifier>", "turn-ended",
  "/Users/<you>/.local/bin/qq_chime", "approval-requested",
  "/Users/<you>/.local/bin/qq_chime", "turn-ended",
]
```

After editing, confirm the TOML still parses with `python3 -c "import tomllib; tomllib.load(open('...','rb'))"`, then restart Codex.

### 3) 🤝 Manual trigger from WorkBuddy

Add a rule to `~/.workbuddy/MEMORY.md` and the assistant will call `qq_chime approval-requested` before each confirmation and `qq_chime turn-ended` on completion. It's plain natural language — edit it however you like.

### 4) 🔁 A sound library: drop it in, switch to it

- Drop any `mp3 / wav / aiff / m4a / caf / ogg` into `~/.local/share/sounds/`.
- `qq_chime list` shows every available track plus the current pick for each event.
- `qq_chime set approval <file>` / `set turn <file>` / `set all <file>`.
- The pointers live in `~/.local/share/sounds/sound_approval` and `sound_turn` (contents = the filename). Delete a pointer and that event falls back to the built-in default.

### 5) 🪶 Pure POSIX shell, zero dependencies

A single 2,482-byte script that needs nothing but macOS's own `afplay`. No package manager, no virtualenv, no daemon, no network call.

---

<a id="quick-start"></a>

## ⚡ 30-second install

### Install it

```bash
# 1. Clone
git clone https://github.com/Melinda-Mel/qq-chime-skill.git
cd qq-chime-skill

# 2. Put the script on PATH
mkdir -p ~/.local/bin
cp qq_chime ~/.local/bin/qq_chime
chmod +x ~/.local/bin/qq_chime

# 3. Install the bundled sounds
mkdir -p ~/.local/share/sounds
cp qq-ke-ke.mp3 滴滴滴声音.mp3 ~/.local/share/sounds/

# 4. Point each event at its sound
printf '%s' "滴滴滴声音.mp3" > ~/.local/share/sounds/sound_approval
printf '%s' "qq-ke-ke.mp3"   > ~/.local/share/sounds/sound_turn

# 5. Hear it once, by hand
qq_chime approval-requested
qq_chime turn-ended
```

`qq_chime` reads audio straight out of `~/.local/share/sounds/`, so it does not need the clone to stay around — delete it once installed.

### Wire it into Codex (automatic)

Edit `notify` in `~/.codex/config.toml`, appending two `[script, event]` pairs while keeping your existing entries:

```toml
notify = [
  "<your existing computer-use notifier>", "turn-ended",
  "/Users/<you>/.local/bin/qq_chime", "approval-requested",
  "/Users/<you>/.local/bin/qq_chime", "turn-ended",
]
```

```bash
# Verify the TOML still parses (needs Python 3.11+ for tomllib)
python3 -c "import tomllib; tomllib.load(open('/Users/<you>/.codex/config.toml','rb'))"
```

Restart Codex, and both approval waits and turn ends will chime on their own.

### Wire it into WorkBuddy (manual)

Append a rule to `~/.workbuddy/MEMORY.md`, for example:

```text
- Before every user confirmation / approval, run `bash ~/.local/bin/qq_chime approval-requested`.
- On every task completion, run `bash ~/.local/bin/qq_chime turn-ended`.
```

### Commands

```bash
qq_chime approval-requested      # play the approval sound (Codex runs this automatically)
qq_chime turn-ended              # play the completion sound (Codex runs this automatically)
qq_chime list                    # list available sounds + the current pick per event
qq_chime set approval <file>     # change the approval sound
qq_chime set turn <file>         # change the completion sound
qq_chime set all <file>          # use one sound for both events
```

Switching is **instant**: Codex and WorkBuddy call the same script and read the same pointers. Want one sound for both events? A single `set all` does it.

### Swap in your own sound

```bash
cp ~/Downloads/your-sound.m4a ~/.local/share/sounds/
qq_chime list                    # confirm it was picked up
qq_chime set approval your-sound.m4a
```

---

<a id="how-it-works"></a>

## 🛠️ Under the hood

```text
┌──────────────────────────  Triggers  ───────────────────────┐
│  Codex  (~/.codex/config.toml → notify hook)                │
│    ├─ approval-requested ──┐                                │
│    └─ turn-ended ──────────┤                                │
│  WorkBuddy (~/.workbuddy/MEMORY.md rule)                    │
│    ├─ approval-requested ──┤                                │
│    └─ turn-ended ──────────┘                                │
└──────────────────────────────┬──────────────────────────────┘
                               │  /Users/<you>/.local/bin/qq_chime <event>
                               ▼
┌─────────────────────────  qq_chime (POSIX sh)  ─────────────┐
│  approval-requested → sound_for approval                    │
│  turn-ended         → sound_for turn                        │
│  list / set ...     → manage the pointer files              │
│                                                             │
│  sound_for: read ~/.local/share/sounds/sound_<event>        │
│             └─ empty / missing file → built-in default      │
└──────────────────────────────┬──────────────────────────────┘
                               │  afplay <absolute path>
                               ▼
                    ~/.local/share/sounds/*.mp3
```

**Why pointer files instead of hard-coded sounds?** Because switching then means editing a one-line text file — no script change, no Codex config change, no service restart. Codex and WorkBuddy share that state for free.

**Fallback behavior:** `sound_for` reads the pointer first; a missing pointer, empty contents, or a deleted audio file all fall back to the built-in default. It never silently plays nothing.

<a id="requirements"></a>

### Requirements

- **macOS** — playback goes through the built-in `afplay`; nothing to install.
- **POSIX shell** — the script is `#!/bin/sh` and runs under `dash`, `bash`, and `zsh`.
- The optional TOML check needs **Python 3.11+** (`tomllib` is built in). Skip it if you don't have it — just run Codex once to confirm.

---

## 📁 Repository layout

```text
qq-chime-skill/
├── qq_chime              # main script: play / list / set, pure POSIX sh
├── qq-ke-ke.mp3          # default "turn ended" sound (original QQ 咳咳)
├── 滴滴滴声音.mp3         # default "approval requested" sound
├── SKILL.md              # Codex / WorkBuddy skill definition and routing rules
├── README.md             # Chinese README
├── README.en.md          # English README (this file)
└── LICENSE               # MIT
```

Everything created at runtime lives in your home directory, not the repo:

```text
~/.local/bin/qq_chime                         # the executable that gets called
~/.local/share/sounds/sound_approval          # current approval sound filename
~/.local/share/sounds/sound_turn              # current completion sound filename
~/.local/share/sounds/<your-sound>.mp3        # the sound library itself
```

---

## 🔒 Security & privacy

- **No network calls.** The script only reads text files and shells out to `afplay`. No telemetry, no uploads.
- **No credentials.** The repo contains no API keys, tokens, or account data — and you need none.
- **No background process.** No daemon, no launchd agent, no login item. It runs once, only when triggered.
- **No privilege escalation.** No `sudo`; it writes only two paths inside your own home directory.
- **Audio is just data.** Only files you place in `~/.local/share/sounds/` get played; the script never scans or uploads other directories.

> ⚠️ The bundled `qq-ke-ke.mp3` and `滴滴滴声音.mp3` are early-QQ notification sounds included as *defaults*. If you plan to redistribute or use them commercially, verify the licensing of the audio yourself — swapping in your own file takes one `qq_chime set`.

---

## 🤝 Contributing

Issues and PRs welcome:

- **New events** — want a third cue (e.g. "error")? Add a branch to the script's `case` and mirror the routing rule in `SKILL.md`.
- **Cross-platform** — playback currently relies on macOS `afplay`. Linux (`paplay` / `aplay`) and Windows support would make a great PR.
- **New sounds** — submit the chime you actually enjoy hearing; better defaults benefit everyone.
- If qq-chime saved you ten minutes of waiting, a ⭐️ helps the next person find it.

## 📄 License

[MIT](./LICENSE) © qq-chime contributors

<div align="center">
<sub>QQ is a trademark of Tencent. This project recreates early QQ notification sounds as default assets and is not affiliated with Tencent in any way.</sub>
<br><br>
<sub>Made for people who Alt-Tab too much.</sub>
</div>
