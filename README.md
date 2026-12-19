<p align="center"><img src="banner.png" alt="Hidden Skills for Astra" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skills-15-0969da?style=flat-square" alt="15 skills">
  <img src="https://img.shields.io/badge/model-GPT--6.3%20Astra-111111?style=flat-square" alt="GPT-6.3 Astra">
  <img src="https://img.shields.io/badge/built%20for-Codex-5b8cff?style=flat-square" alt="Codex">
  <img src="https://img.shields.io/badge/also%20works%20in-Claude%20Code%20%C2%B7%20Cursor-a855f7?style=flat-square" alt="Claude Code, Cursor">
  <img src="https://img.shields.io/badge/install-1%20file%2C%20no%20scripts-22c55e?style=flat-square" alt="1 file, no scripts">
  <img src="https://img.shields.io/github/stars/w1nklerr/hidden-skills-for-astra?style=flat-square&logo=github&label=stars&color=ffcf5a" alt="stars">
  <img src="https://img.shields.io/badge/license-MIT-444444?style=flat-square" alt="MIT">
</p>

<p align="center">
  <a href="#-install"><img src="https://img.shields.io/badge/INSTALL-IN%201%20COMMAND-0969da?style=for-the-badge&logo=github&logoColor=white&labelColor=444444" alt="Install in 1 command"></a>
  <a href="https://x.com/w1nklerr"><img src="https://img.shields.io/badge/FOLLOW-%40W1NKLERR-000000?style=for-the-badge&logo=x&logoColor=white&labelColor=444444" alt="Follow @w1nklerr"></a>
</p>

<p align="center">
  <b><a href="#-what-is-this">⚡ What</a></b> ·
  <b><a href="#-pick-a-skill">🧭 Pick a skill</a></b> ·
  <b><a href="#-install">🚀 Install</a></b> ·
  <b><a href="#-the-15-skills">🧰 The 15 skills</a></b> ·
  <b><a href="#-before-and-after">📊 Before / after</a></b> ·
  <b><a href="#-faq">❓ FAQ</a></b> ·
  <b><a href="#-uninstall">🧹 Uninstall</a></b>
</p>

<p align="center">⭐ If this saves you tokens, star the repo so others can find it, and follow <a href="https://x.com/w1nklerr">@w1nklerr</a> for more Astra setups.</p>

---

## ⚡ What is this?

GPT-6.3 Astra is one of the strongest coding models right now, and it can run for hours in Codex Persistent mode. Out of the box it still wastes a lot:

- 📖 **It reads too much:** whole files, full logs, the same file twice.
- ✏️ **It rewrites too much:** whole files to change three lines, sometimes losing code on the way.
- 📦 **It trusts every package name**, even ones that do not exist.
- ✅ **It says "done" too early**, before anything was actually run.
- 🎥 **It ignores its best new trick:** Astra can watch video, almost nobody uses it for QA.

**Hidden Skills for Astra** is one `AGENTS.md` file with 15 skills that fix all of that. Codex reads `AGENTS.md` automatically, so there is nothing to configure: drop the file in, and the next message already follows the skills.

> [!TIP]
> No scripts, no API keys, no config changes. It is a single text file you can read in five minutes before you trust it.

---

## 🧭 Pick a skill

You don't need to remember the names. Just say what you want, Astra picks the skill. If you want a specific one, name it.

| You want to... | Say this to Astra |
|---|---|
| Spend fewer tokens on everything | `Follow token-saver and cache-saver for this whole session` |
| Start in a big unknown repo | `Run repo-map, then <task>` |
| Leave it working overnight | `Use persistent-runner and safe-rollback. Goal: ... Done when: ...` |
| Continue tomorrow without re-explaining | `Run context-checkpoint` → next day: `Read PROGRESS.md and continue` |
| Use a tool or framework you haven't set up | `Run skill-scout for <topic>` |
| Add a dependency safely | `Use package-guard before installing anything` |
| Commit without leaking keys | `Run secret-guard before the commit` |
| Fix a bug you recorded | `Use bug-from-video on bug.mp4` |
| Rebuild an app you recorded | `Use clone-from-video on app.mp4` |
| Check an animation or UI | `Finish with video-qa` |
| Be sure it actually works | `Follow proof-before-done` |

---

## 🚀 Install

### Option 1: let Astra do it (recommended)

Paste this into Codex inside your project:

```text
Download https://raw.githubusercontent.com/w1nklerr/hidden-skills-for-astra/main/AGENTS.md
Read it fully before saving and show me a 5-line summary of what it asks you to do.
If my project already has an AGENTS.md, append it at the end instead of replacing it.
Then follow it for the rest of this session.
```

### Option 2: one command

**macOS / Linux**

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/w1nklerr/hidden-skills-for-astra/main/AGENTS.md
```

**Windows (PowerShell)**

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/w1nklerr/hidden-skills-for-astra/main/AGENTS.md -OutFile AGENTS.md
```

### Already have an AGENTS.md?

Append instead of overwriting:

```bash
curl -s https://raw.githubusercontent.com/w1nklerr/hidden-skills-for-astra/main/AGENTS.md >> AGENTS.md
```

```powershell
(Invoke-WebRequest https://raw.githubusercontent.com/w1nklerr/hidden-skills-for-astra/main/AGENTS.md).Content | Add-Content AGENTS.md
```

### Using Claude Code or Cursor?

Same file, different name: save it as `CLAUDE.md` for Claude Code, or add it as a project rule in Cursor.

**Requirements:** Codex with GPT-6.3 Astra (any plan that has it). Nothing else. `ffmpeg` and Playwright are only needed for the video skills, and Astra installs them when you ask.

---

## 💬 Use it

```text
Read AGENTS.md and LESSONS.md, run repo-map, then <your task>.
Follow token-saver the whole time and prove it works before you say done.
```

1. The first time in a project, Astra writes `MAP.md`. After that it reads the map instead of the code.
2. Every mistake it fixes goes into `LESSONS.md`, so it won't make it again next session.
3. On long runs it keeps `RUN.md` and `PROGRESS.md`, so you can stop and continue any time.

---

## 🧰 The 15 skills

<table>
<tr>
<td width="50%"><img src="card-01.png" alt="Save tokens"></td>
<td width="50%"><img src="card-02.png" alt="Work alone"></td>
</tr>
<tr>
<td width="50%"><img src="card-03.png" alt="Stay safe"></td>
<td width="50%"><img src="card-04.png" alt="Use the eyes"></td>
</tr>
</table>

### 💸 Save tokens

| Skill | Use it when | What it does |
|---|---|---|
| **token-saver** | Always | Search before reading, read line ranges, trim command output, batch commands, keep replies short |
| **cache-saver** | Long sessions, API use | Keeps the stable part of every prompt identical so it hits the prompt cache, which is billed far cheaper |
| **repo-map** | First time in a repo with 30+ files | Explores once and writes a 120-line `MAP.md`, then reads the map instead of the code |
| **context-checkpoint** | After ~30 steps or before stopping | Saves goal, decisions, next steps and traps to `PROGRESS.md` |
| **patch-not-rewrite** | Any edit to an existing file | Smallest exact edit, then `git diff --stat` to catch lost code |

### 🌙 Work alone for hours

| Skill | Use it when | What it does |
|---|---|---|
| **persistent-runner** | Persistent mode, overnight runs | Writes `RUN.md` with goal, "done when", budget and limits, and stops looping after 3 failed tries |
| **safe-rollback** | Refactors, migrations, upgrades | Own branch plus a git checkpoint before every risky step, undo with one command |
| **lessons-log** | Every session | Reads and updates `LESSONS.md`, so the same mistake never costs tokens twice |
| **skill-scout** | New framework, format or workflow | Searches GitHub for matching skills, reads them for risks, installs only after your yes |

### 🛡️ Stay safe

| Skill | Use it when | What it does |
|---|---|---|
| **package-guard** | Before any `npm` / `pip` / `cargo` install | Checks the package exists, is not brand new, not a typo of a popular one, and pins the version |
| **secret-guard** | Before every commit | Scans staged changes for keys, tokens and private keys and fixes `.gitignore` |
| **proof-before-done** | Before saying "done" | Requires test output, a curl response, screenshots or stills, run in this session |

### 👁️ Use the eyes

| Skill | Use it when | What it does |
|---|---|---|
| **video-qa** | UI, animation or rendered video | Records a short clip and checks it as video, contact sheet first to save tokens |
| **bug-from-video** | You recorded a bug | Finds the exact second it breaks, writes a failing test, then fixes it |
| **clone-from-video** | You recorded an app you want your own version of | Writes `SPEC.md` of screens, flows and motion, then builds an original version |

Every skill is in [`AGENTS.md`](AGENTS.md) in full. Read it, it's short.

<p align="center"><img src="skills-sheet.png" alt="All 15 skills" width="70%"></p>

---

## 📊 Before and after

| | Astra out of the box | Astra + Hidden Skills |
|---|---|---|
| Finding code | Opens whole files | `rg` first, reads 40 lines |
| Big repo | Re-explores every session | Reads `MAP.md` |
| Small fix | Rewrites the file | Patches 3 lines |
| Same mistake | Again next session | Already in `LESSONS.md` |
| New package | Installs whatever name it thought of | Checks it exists and is not a fake |
| Overnight run | Can drift or loop for hours | Goal, budget, 3-strike rule, checkpoints |
| "Done" | "It should work now" | Test output or screenshots |
| Animations | One screenshot | Checked as video |

---

## 💡 Why these 15

- **Tokens are the real bill.** Most waste comes from reading and printing things nobody needed, not from thinking.
- **Prompt caching is the cheapest win nobody sets up.** It only works when the start of the prompt never changes.
- **Long runs fail in two ways:** drift and loops. A written goal and a three-strike rule stop both.
- **Agents are now a supply-chain target.** Made-up package names and leaked keys are the two most expensive mistakes an agent can make.
- **Astra can watch video.** That makes it the first model that can QA motion and reproduce bugs from a screen recording.

---

## 🔧 What it changes

- ✅ Adds one file: `AGENTS.md` in your project root, or appends to yours.
- ✅ While working, Astra may create `MAP.md`, `LESSONS.md`, `PROGRESS.md`, `RUN.md`, `SPEC.md` and `SKILLS.md` in your project. All plain text.
- ❌ Never touches your Codex config, global settings or other projects.
- ❌ No install scripts, no binaries, no API keys, no telemetry.
- ❌ Never installs a package or skill, deploys, deletes data or force pushes without your explicit yes.

---

## 🧹 Uninstall

Delete the file:

```bash
rm AGENTS.md          # macOS / Linux
del AGENTS.md         # Windows
```

If you appended it to your own `AGENTS.md`, delete everything from `# Hidden Skills for Astra` to the end.

The helper files (`MAP.md`, `LESSONS.md`, `PROGRESS.md`, `RUN.md`) are yours, keep them or delete them.

---

## ❓ FAQ

<details>
<summary><b>Does it work with other models?</b></summary>

Yes. The skills are plain instructions, so they work with any model in Codex, and in Claude Code or Cursor. The video skills need a model that can watch video, like GPT-6.3 Astra.
</details>

<details>
<summary><b>Will it make Astra slower?</b></summary>

Usually faster. Reading less and not re-exploring the repo saves more time than the extra checks cost. `proof-before-done` adds a test run at the end, which is the point.
</details>

<details>
<summary><b>Is it official?</b></summary>

No. It's a community project, not affiliated with or endorsed by OpenAI.
</details>

<details>
<summary><b>Can I use only some skills?</b></summary>

Yes. Delete the `# Skill:` sections you don't want from your copy of `AGENTS.md`.
</details>

---

## 🙌 Found a mistake?

Open an issue or a pull request. New skill ideas are welcome too.

## 🙏 Credits and license

Made by [@w1nklerr](https://x.com/w1nklerr). Released under the [MIT license](LICENSE).

> [!NOTE]
> **New here?** Start with Option 1 in [Install](#-install): paste one prompt, and Astra sets everything up and tells you what it did.

<p align="center">
  <a href="#-install"><img src="https://img.shields.io/badge/INSTALL-IN%201%20COMMAND-0969da?style=for-the-badge&logo=github&logoColor=white&labelColor=444444" alt="Install"></a>
  <a href="https://x.com/w1nklerr"><img src="https://img.shields.io/badge/FOLLOW-%40W1NKLERR-000000?style=for-the-badge&logo=x&logoColor=white&labelColor=444444" alt="Follow"></a>
</p>

<p align="center"><sub>Not affiliated with or endorsed by OpenAI. The OpenAI, Codex and GitHub names and logos belong to their owners and are shown only to say what this works with.</sub></p>
