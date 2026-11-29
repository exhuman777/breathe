```text
    __                    __  __       
   / /_  ________  ____ _/ /_/ /_  ___ 
  / __ \/ ___/ _ \/ __ `/ __/ __ \/ _ \
 / /_/ / /  /  __/ /_/ / /_/ / / /  __/
/_.___/_/   \___/\__,_/\__/_/ /_/\___/ 
```

<p align="center"><em>Meditation for vibe coders. Breathe while Claude builds.</em></p>

<p align="center">
  <a href="https://exhuman777.github.io/breathe">Website</a> &middot;
  <a href="#install">Install</a> &middot;
  <a href="#techniques">Techniques</a> &middot;
  <a href="#how-it-works">How it works</a> &middot;
  <a href="LICENSE">MIT</a>
</p>

## What it is

breathe (breAIth) is a terminal app for people who code with Claude Code. When Claude starts working, it plays a guided breathing session with a rotating 3D wireframe. When Claude finishes or asks for permission, it plays a gong and gives control back to you. One Python file, no dependencies.

## Why

Waiting for an agent is dead time. You open another tab and lose the thread. breathe fills that gap with a breath cycle, and a sound tells you when to return.

## Install

Requires Python 3 and macOS (sounds use `afplay` and system sounds).

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/exhuman777/breathe/main/breathe.py -o ~/.local/bin/breathe
chmod +x ~/.local/bin/breathe
```

Or run from a clone:

```bash
git clone https://github.com/exhuman777/breathe.git
cd breathe && python3 breathe.py
```

Connect it to Claude Code. This writes two scripts to `~/.claude/hooks/` and adds hook entries to `~/.claude/settings.json`:

```bash
breathe --install-hooks --confirm
```

(From a clone: `python3 breathe.py --install-hooks --confirm`.)

## Usage

Start `breathe` in its own terminal window and leave it open. On first launch it asks for a mode, then a technique. It saves your choice in `~/.breaith/config.json`.

```bash
breathe                      # launch, use saved choice
breathe --technique box      # start with a technique (box, relax, focus, energy)
breathe --silent             # no sound
```

Keys: `t` cycles technique, `s` toggles sound, `Esc` or `h` goes back to the menu, `q` quits.

## Modes and techniques

Two modes:

- **Breathing:** guided breath cycle with 3D visuals.
- **Meditation:** silent timer with geometry (wireframe, sacred geometry or Lissajous).

Four techniques:

| Key | Pattern (seconds) | Purpose |
|-----|-------------------|---------|
| `box` | 4-4-4-4 | stress control |
| `relax` | 4-7-8 | deep relaxation |
| `focus` | 4-4-6-2 | clarity |
| `energy` | 20 fast breaths, then a 15 s hold | activation |

One cycle of `box`:

```text
  inhale 4s     hold 4s      exhale 4s     hold 4s
  ░░░▒▒▒▓▓██    ██████████   ██▓▓▒▒▒░░░    ░░░░░░░░░░
```

## How it works

```text
you send Claude a task
        |
Claude calls Bash / Edit / Write   -> PreToolUse hook touches /tmp/breathe-start-signal
        |
breathe wakes up: 3D shape + breath cycle
        |
Claude stops or asks permission    -> Stop / Notification hook touches /tmp/breathe-end-signal
        |
gong, optional journal line, back to idle
```

The hooks only touch signal files in `/tmp`. breathe polls them, and it also watches the modification time of Claude's transcript files under `~/.claude/projects/` to tell whether Claude is still working. While idle, a small companion and a starfield wait on screen.

The three hooks that `--install-hooks` adds:

- `PreToolUse` on `Bash|Edit|Write`: start signal (async).
- `Stop`: end signal.
- `Notification` on `permission_prompt`: end signal.

After a session you can write a thought in a journal screen. Enter saves it to `~/.breaith/journal.md`, Esc skips.

## What is inside

```text
breathe.py            the whole app (curses TUI, breathing engine, hook installer)
hooks/
  breathe-start.sh    touch /tmp/breathe-start-signal
  breathe-stop.sh     touch /tmp/breathe-end-signal
docs/index.html       landing page (GitHub Pages)
CLAUDE.md             notes for working on the code
LICENSE               MIT
```

## License

[MIT](LICENSE).

## Author

[github.com/exhuman777](https://github.com/exhuman777)
