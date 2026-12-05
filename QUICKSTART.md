# motion-studio — Quick Start

Get the motion-graphics skill into your agent in under 5 minutes.

**What you get:** an agent skill that turns your coding agent into a
motion-graphics studio — reels, ads, explainers, music videos, short films,
edits, cartoons, product views and data videos as finished MP4s.
**Price:** free (MIT). Also listed free on
[Agensi](https://www.agensi.io/skills/motion-studio).

## 1. Check the prerequisites

```bash
ffmpeg -version   # also provides ffprobe
node --version    # 20 or newer
python3 --version # 3.x
google-chrome --version  # or chromium — headless rendering
```

Or run the skill's own check after install:
`python3 motion-studio/scripts/setup.py`.
It prints STATUS OK or the missing tools. Missing Chrome only blocks the
HyperFrames render path; everything else still installs.

## 2. Install (pick one)

**Fastest — one command (Claude Code, Codex, Gemini, Antigravity):**

```bash
npx skills add mobin1384at/Motion-studios
```

**From the repo:**

```bash
git clone https://github.com/mobin1384at/Motion-studios
cd Motion-studios
./install.sh            # macOS / Linux
.\install.ps1           # Windows PowerShell
```

The scripts copy the skill to every agent path they find. They never touch
your projects; the project copy (`.agents/skills/`) is made only when you
run the script inside a project folder.

**Per agent, by hand:**

| Agent | Personal (all projects) | Project only |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |

Copy the `motion-studio` folder (the one with `SKILL.md` directly inside
it) into the path. `~/.agents/skills/` also works for Gemini CLI and
Antigravity; `.agents/skills/` works for Codex, Gemini CLI and Antigravity.

**Gemini CLI only:**

```bash
gemini skills install https://github.com/mobin1384at/Motion-studios
```

**ChatGPT web** cannot install a skill zip. Create a Project, paste
`SKILL.md` into its custom instructions and upload the `references/` files
you need — full steps in `INSTALL.md`.

## 3. Fonts (GitHub checkout only)

The release zip already has the fonts. A GitHub checkout does not:

```bash
python3 scripts/fetch_fonts.py
```

It downloads Vazirmatn and Lalezar from their official sources and checks
them by md5.

## 4. Verify

```text
/skills            # Claude Code / Codex — motion-studio should be listed
/skills list       # Gemini CLI
```

Then ask for a motion task, for example: "make a 10 s reel from this
script". If the skill does not appear in Claude Code, run `/reload-skills`
once.

## Troubleshooting

- **Skill not listed:** the folder must be named exactly `motion-studio`
  and `SKILL.md` must sit directly inside it — one extra folder level is
  the most common mistake.
- **No Chrome:** install Google Chrome or Chromium, or set
  `PUPPETEER_EXECUTABLE_PATH` to a Chrome binary. Without it, rendering
  falls back to the install instructions in the skill.
- **Gemini CLI moved:** free / Google AI Pro / Ultra users were moved to
  Antigravity CLI (`agy`) on 2026-06-18. Use the Antigravity paths above.
- **Full install reference:** see `INSTALL.md`.
