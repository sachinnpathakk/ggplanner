# 🎩 Skill Concierge (`skill-concierge`)

> Autonomous skill discovery, diagnosis, and workflow orchestrator for AI coding agents (Antigravity, Cursor, Claude Code, OpenClaw).

Instead of forcing users to memorize 50+ slash commands or guess which skill solves their problem, `skill-concierge` acts as an intelligent pair-programmer: it diagnoses your raw request, matches it against your installed skills, lets you exclude or swap tools interactively, and chains the selected skills together to build the final deliverable.

---

## ⚡ The 4-Step Protocol

1. **Diagnosis**: Breaks down your prompt into distinct operational challenges (e.g., *Visual Slop*, *Copy Friction*, *Offer Structure*).
2. **Arsenal Match**: Scans `~/.gemini/config/skills/` and presents a custom-curated skill lineup with plain-English rationales.
3. **Interactive Steering**: Pauses and gives you full control—letting you drop, swap, or bundle skills before anything gets built.
4. **Chained Execution**: Runs the approved skills in their optimal sequence to generate the final code, copy, or design.

---

## 📦 How to Install (For You & Friends)

### For Google Antigravity Users:
```bash
git clone https://github.com/sachinnpathakk/skill-concierge.git ~/.gemini/config/skills/skill-concierge
```

### For Cursor / Claude Code / VS Code:
```bash
git clone https://github.com/sachinnpathakk/skill-concierge.git .agent/skills/skill-concierge
```

---

## 🛠 How to Use It

In chat, invoke:

```text
/skill-concierge I want to build a landing page for my new brand
```
or
```text
/skill-concierge audit my current website and fix the copy and UI
```

The concierge will immediately break down your problem, show you your matching skills, and wait for your green light.

## License
MIT © Sachin Pathak
