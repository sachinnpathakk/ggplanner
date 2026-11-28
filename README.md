# ggplanner

A tool router for AI agent skills. Tell it what you want to build. It scans your local skills, shows you the ones that fit, asks what you want to keep or drop, and runs them in order.

Works with Antigravity, Cursor, Claude Code, and other agent environments that support local skills.

## Why this exists

Most people install dozens of skills and forget what they have. When a task comes up, you end up guessing which slash command handles design, which handles copy, and which handles code.

`ggplanner` stops the guessing:
- It looks at your prompt and identifies the real tasks (copy, layout, micro-interactions, offer design).
- It checks your installed skills and lists the ones that solve those tasks.
- It asks you to confirm, swap, or drop tools before running anything.
- It chains the approved skills together to produce the final output.

## Installation

### Antigravity
Clone directly into your global skills directory:

```bash
git clone https://github.com/sachinnpathakk/ggplanner.git ~/.gemini/config/skills/ggplanner
```

### Cursor / Claude Code / VS Code
Clone into your project's skills folder:

```bash
git clone https://github.com/sachinnpathakk/ggplanner.git .agent/skills/ggplanner
```

## How to use

Run the command followed by what you want to do:

```text
/ggplanner I need a landing page for a coffee brand. Strong visual style, no generic templates.
```

Or for existing work:

```text
/ggplanner review my pricing page and fix the conversion bottlenecks
```

### What happens next

1. You get a short breakdown of the problem.
2. You see a table of matching skills from your local setup.
3. You choose to keep them all, drop one, or pick an alternative.
4. The approved skills run in sequence to build your deliverable.

## Structure

```
ggplanner/
├── SKILL.md      # Execution rules and workflow logic
└── README.md     # Installation and usage
```

## License

MIT (c) Sachin Pathak
