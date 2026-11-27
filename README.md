<p align="center">
  <img src="assets/banner.svg" alt="The 1550+ SAT Obsidian Vault" width="100%">
</p>

<h1 align="center">The 1550+ SAT Obsidian Vault</h1>

<p align="center">
  <b>A complete Digital SAT second brain: every math pattern, Desmos method, grammar rule, and reading strategy, organized as linked Obsidian notes.</b><br>
  Built to double as the knowledge base for an AI tutor (Claude) that fixes your <i>process</i>, not just your answers.
</p>

<p align="center">
  <img alt="Obsidian" src="https://img.shields.io/badge/Obsidian-vault-7c3aed?logo=obsidian&logoColor=white">
  <img alt="Digital SAT" src="https://img.shields.io/badge/Digital%20SAT-Math%20%2B%20R%26W-2563eb">
  <img alt="Claude ready" src="https://img.shields.io/badge/Claude-tutor%20ready-d97706">
  <img alt="Dark mode" src="https://img.shields.io/badge/theme-dark%20%26%20minimal-111827">
</p>

---

## ✨ What's inside

| Section | What you get |
|---|---|
| **01 Process** | The Prediction Loop training method, the Hard Question Checklist (what to do when you blank), a Process Rules template, and how improvement actually happens |
| **02 Desmos** | Every question type you can solve start to finish in Desmos, with test weights: single variable equations, systems, number of solutions, regression (table, list, "true for all x"), isolation, factoring, circles, and more |
| **03 Non-Desmos** | Function word problems (14% of math), percents, unit conversion, data and statistics, probability, generalization, all of geometry and trig, time-saving hacks |
| **04 Triggers** | A **"see X → do Y" Trigger Map** covering every math pattern, built for active recall |
| **05 Test Strategy** | What an 800 math scorer does differently, pattern recognition, preventing silly mistakes, solving hard questions, test anxiety, test week, test morning |
| **06 English** | Grammar (punctuation, verbs, other patterns), all 8 transition categories with their stats, the 8-step reading process, red and green flag words, bullet-point questions |
| **CLAUDE.md** | An operating manual that turns Claude into a professional SAT tutor that uses this vault |

### The knowledge graph
<p align="center">
  <img src="assets/graph.svg" alt="Graph of the vault's linked notes" width="85%">
</p>

Every note links to related notes. Open **Graph view** in Obsidian and you can see how Desmos methods, triggers, and test strategy connect.

---

## 🎯 How it helps you

- **Pattern recognition, fast.** The 800-scorer gap is mostly *recognizing* a question instantly. The Trigger Map and topic notes are written as triggers and moves, not textbook chapters.
- **Process over guessing.** Each topic gives the exact steps, the traps College Board sets, and how to verify, so you stop "trying random things in Desmos."
- **A blank-proof plan for hard questions.** Target → Translate → Tool, then a pivot ladder when your first path fails.
- **English quick wins.** Rule-based grammar, a statistical transitions playbook, and red and green flag words for when you have to guess.
- **An AI tutor that remembers.** With `CLAUDE.md`, Claude reads your Process Rules and session notes, finds where your thinking split from the expert path, and logs the fix.

---

## 🚀 Install (2 minutes)

1. **Get Obsidian** (free): <https://obsidian.md>
2. **Download this vault.** Click **Code → Download ZIP** and unzip it, or:
   ```bash
   git clone https://github.com/<your-username>/1550-sat-obsidian-vault.git
   ```
3. In Obsidian: **Open folder as vault** → select the unzipped folder.
4. When asked, click **Trust author and enable plugins** (only core plugins are used. There are no community plugins).
5. Open **`00 Home`**. It's your dashboard. Theme, graph colors, and bookmarks are already configured.
   - If the styling doesn't show: **Settings → Appearance → CSS snippets → enable `sat-brain`**.

```
1550+ SAT Obsidian Vault/
├── 00 Home.md              ← start here
├── CLAUDE.md               ← AI tutor operating manual
├── 01 Process/             ← how to train and how to fix mistakes
├── 02 Desmos/              ← every Desmos method
├── 03 Non-Desmos/          ← every non-calculator skill
├── 04 Triggers/            ← Trigger Map (see X → do Y)
├── 05 Test Strategy/       ← 800-scorer habits, test week, test day
├── 06 English/             ← grammar, transitions, reading
├── Sessions/               ← your session logs (empty, for you)
└── .obsidian/              ← dark theme, graph colors, bookmarks
```

---

## 📚 How to study with it

```mermaid
flowchart LR
    A[Learn a topic note] --> B[Do practice questions]
    B --> C{Predict the full<br/>path before solving}
    C -->|right| D[Execute + verify<br/>a different way]
    C -->|wrong / stuck| E[Pivot ladder<br/>Hard Question Checklist]
    D --> F[Reread the question<br/>word by word]
    E --> G[Find the split point<br/>vs the explanation]
    G --> H[Write a 'see X → do Y'<br/>rule in Process Rules]
    H --> B
    F --> B
```

1. **Learn:** read a topic note, then cover the right column of the Trigger Map and quiz yourself.
2. **Practice with the Prediction Loop:** after every line of a question, predict where it's going and which tool you'll use.
3. **Miss one? Don't just read the explanation.** Find the exact step where your thinking split from the right path and write a rule in `Process Rules`.
4. **Take practice tests only when you've improved**, review immediately, and repeat. (See `Getting to 1450+`.)

---

## 🤖 Make the vault a brain for Claude (your personal SAT tutor)

The vault includes **`CLAUDE.md`**, which tells Claude how to tutor:
- Diagnose your **process**: what you predicted, which tool you chose, where you got stuck.
- Find the **split point** and label it (missed trigger, wrong tool, setup, silly mistake, misread, didn't pivot).
- Install a **"see X → do Y" rule** in `Process Rules.md` and **re-test** it later in the session.
- Use the course's methods (Desmos-first, plug in points, pivot ladder) instead of generic advice.
- Log every session in `Sessions/`.

### Option A: Claude Code (best; Claude reads and updates the vault)
```bash
cd "path/to/1550+ SAT Obsidian Vault"
claude
```
Claude Code loads `CLAUDE.md` automatically. Try:
> *"Tutor me on SAT math. Here's a question I missed and what I was thinking at each step: …"*

### Option B: Claude desktop app
Start a chat, add the vault folder (the **+** menu → add folder), and say:
> *"Read CLAUDE.md in my vault and act as my SAT tutor."*

### Option C: Claude.ai Projects
Create a Project, paste `CLAUDE.md` into the **project instructions**, and upload the topic notes as project knowledge. Claude can read the notes but can't write to your vault, so copy any new Process Rules back yourself.

> 💡 **Tip:** send a screenshot of the question *plus* your step-by-step thinking. The more of your process Claude sees, the more precise the fix.

---

## 🙏 Credits and disclaimer

- These notes summarize strategies taught in **The 1550 Formula** course by **James Lu**, rewritten as study notes. If they help, consider supporting the original course.
- SAT® is a trademark registered by the College Board, which is not affiliated with and does not endorse this project.
- This is a free student resource with no guarantees. Practice with official Bluebook tests.

<p align="center"><i>Lock in. Predict. Fix the process. 1550+.</i></p>
