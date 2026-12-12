# studymaxx

Turn ChatGPT or Claude into a 1-to-1 tutor that **tests you first, plans the lesson around what you actually don't know, then teaches it so it sticks**, instead of dumping a wall of text on you.

Works with **ChatGPT** (any plan) or **Claude**. Optional: live lesson notes in [Obsidian](https://obsidian.md) and lessons built from your own class notes.

---

## How it works

Every session runs three phases:

1. **Probe.** The tutor quizzes you, one multiple-choice question at a time (there's always an "I don't know" option). It's mapping the edge of what you know: if you get everything right, the questions get harder until something breaks. No explaining yet.
2. **Plan.** It shows you its plan and a small **dependency map**: the rock-solid basics at the top, your goal at the bottom, and how each idea builds on the last. You OK it before anything is taught.
3. **Teach.** One idea at a time: *why we need it → what it is → how it connects to what you already have → one quick question to check it landed.*

Two rules drive the teaching:
- **Unconditional truths first.** Start from facts you can accept with zero caveats, and build everything else on them.
- **"How could I have discovered this?"** Every step is motivated, so nothing feels like a random fact to memorize.

The full method is in [`.agents/skills/teach/SKILL.md`](.agents/skills/teach/SKILL.md).

---

## Pick your setup

| | What you get | Setup time |
|---|---|---|
| **A. ChatGPT Project** (website or app) | The tutor, in chat. Easiest. | 5 min |
| **B. Claude Project** (claude.ai or app) | Same thing, on Claude. | 5 min |
| **C. Codex** (comes with ChatGPT) | Everything, plus lesson notes written live into Obsidian and checked diagrams. | 15 min |
| **D. Claude Code** (paid Claude plan) | Same as C, on Claude. | 15 min |

Not sure? Start with **A** (or **B** if you use Claude). You can move to C/D later.

---

## A. ChatGPT Project

1. Download these three files from the [`web/`](web/) folder (open each one, then click the download icon at the top right of the file view):
   - `PROJECT_INSTRUCTIONS.md`
   - `teach-SKILL.md`
   - `visualize-SKILL.md`
2. In ChatGPT, click **New project** in the sidebar and name it (e.g. "Tutor").
3. Open the project's settings (the **⋯** or gear next to its name) → **Instructions**. Open `PROJECT_INSTRUCTIONS.md`, copy **everything** in it, paste it in, and save.
4. In the project, click **Add files** and upload `teach-SKILL.md` and `visualize-SKILL.md`.
5. **(Recommended) Add your class material.** Upload your notes, handouts, homework or review-packet PDFs to the same project. The tutor uses them to quiz you on what *your* class covered, in your teacher's notation.
   - Or connect Google Drive: **Settings → Apps** (called "Connectors" on some versions) → Google Drive. Availability depends on your plan and country.
6. Start a **new chat inside the project** and type:
   ```
   teach me the chain rule
   ```

To save a session to your notes, type `wrap up` at the end. You'll get one clean Markdown summary to copy anywhere.

> Menu names in ChatGPT move around. If you can't find **Instructions**, look for "Customize project" or "Project settings".

---

## B. Claude Project

Same idea as A:

1. Download the same three files from [`web/`](web/).
2. On [claude.ai](https://claude.ai), go to **Projects → Create project**.
3. Click **Set project instructions** (or "Edit" next to Instructions), paste everything from `PROJECT_INSTRUCTIONS.md`, and save.
4. Under **Project knowledge**, click **+** and upload `teach-SKILL.md`, `visualize-SKILL.md`, and any class notes or PDFs.
   - Google Drive: if your plan has it, use **+ → Add from Google Drive** in Project knowledge.
5. Start a chat in the project: `teach me the chain rule`.

---

## C. Codex (full setup with Obsidian)

Codex is OpenAI's coding agent. It's included with ChatGPT plans, and it can write your lesson notes and diagrams straight into files on your computer.

**1. Install the tools (once)**
- [Node.js](https://nodejs.org) (LTS version), [Git](https://git-scm.com/downloads), and [Obsidian](https://obsidian.md).
- Then, in a terminal:
  ```bash
  npm install -g @openai/codex
  ```

**2. Get this repo**
```bash
git clone https://github.com/WaffleKraken/studymaxx.git
```
```bash
cd studymaxx
```

**3. Open it in Obsidian**
Obsidian → **Open folder as vault** → choose the `studymaxx` folder. LaTeX and Mermaid diagrams render on their own; there's nothing to install.

**4. Add your class material (optional, recommended)**
Drop PDFs, docs or photos of your notes into the `sources/` folder. They stay on your computer; `.gitignore` keeps them out of git.

**5. Start a session**
In the `studymaxx` folder:
```bash
codex
```
Sign in with your ChatGPT account the first time. Then type:
```
$teach the chain rule
```
(`$` mentions a skill. Typing `teach me the chain rule` works too.)

Put the terminal and Obsidian side by side. The lesson fills in at `notes/the-chain-rule.md` as you go.

---

## D. Claude Code (full setup with Obsidian)

Same as C, on Claude. Needs a paid Claude plan (Pro or Max) or an API key.

1. Install [Git](https://git-scm.com/downloads) and [Obsidian](https://obsidian.md), then Claude Code. On Mac or Linux:
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
   Windows and other options: [Claude Code setup docs](https://docs.claude.com/en/docs/claude-code/setup).
2. Clone the repo and open it in Obsidian (steps C2–C4 above).
3. In the `studymaxx` folder, run:
   ```bash
   claude
   ```
   Log in the first time, then type:
   ```
   /teach the chain rule
   ```

In Claude Code, quiz questions pop up as clickable options.

---

## What's in here

```
studymaxx/
├── AGENTS.md                 ← tutor rules (Codex reads this; Claude Code reads it via CLAUDE.md)
├── CLAUDE.md                 ← Claude Code extras
├── .agents/skills/           ← teach + visualize skills (Codex)
├── .claude/skills/           ← same skills (Claude Code)
├── web/                      ← files for ChatGPT / Claude Projects
│   ├── PROJECT_INSTRUCTIONS.md
│   ├── teach-SKILL.md
│   └── visualize-SKILL.md
├── notes/                    ← lesson notes appear here (C/D)
├── assets/                   ← diagrams appear here (C/D)
└── sources/                  ← your class material (C/D; not committed)
```

If you edit a skill, update all three copies (`.agents/skills/`, `.claude/skills/`, `web/`).

---

## Tips

- **Say "I don't know" when you don't.** A guess hides the gap the tutor is looking for.
- **Give the one-sentence reason.** It shows the tutor *why* you got something wrong, which is often more useful than *that* you got it wrong.
- **Push back on the plan** if it starts too low or aims at the wrong thing. That's what the OK step is for.
- **Low energy?** Say "just explain it". The tutor switches from asking to narrating.
- **Prepping for a test?** Tell it what the test covers during the probe phase.
- **The tutor checks facts,** but it's still an AI. If something contradicts your textbook or teacher, ask it to double-check.

## Privacy

If you fork this repo and push it, everything in `notes/` gets published with it. Keep the fork **private** if your notes are personal. `sources/` is never committed.
