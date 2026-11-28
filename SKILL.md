---
name: skill-concierge
description: |
  Intelligent Skill Router and Workflow Concierge.
  Diagnoses the user's raw request, maps it against their installed skills inventory,
  presents the matched skills with plain-English rationales, enables interactive customization
  (excluding, swapping, or bundling skills), and orchestrates the final multi-skill execution pipeline.
  Use whenever the user invokes /skill-concierge, asks "what skills should I use", or needs an intelligent workflow orchestrated.
---

# Skill Concierge: Autonomous Tool Router & Workflow Orchestrator

`skill-concierge` solves skill discovery, selection, and orchestration. Instead of requiring users to remember dozens of slash commands or guess which skill solves their problem, `skill-concierge` acts as an expert pair-programmer that triages requests, matches them to installed skills, and lets the user steer the pipeline before building.

---

## When to Use This Skill
- The user invokes `/skill-concierge`.
- The user has a broad, vague, or multi-faceted task and doesn't know which skills to combine.
- The user asks *"which skills do I have for this?"* or *"orchestrate this workflow"*.

---

## The 4-Step Concierge Protocol

Every invocation must follow this sequential protocol:

```
[User's Raw Task / Idea]
   │
   ▼
Step 1: Problem Diagnosis
   │  Identify the underlying creative/technical challenges in plain English
   ▼
Step 2: Inventory Match & Skill Lineup
   │  Scan installed skills (~/.gemini/config/skills/) and explain what each does
   ▼
Step 3: Interactive Steering & Customization
   │  Allow the user to exclude, swap, or bundle skills before execution
   ▼
Step 4: Orchestrated Pipeline Execution
   │  Summarize the agreed plan and execute the selected skills in sequence
```

---

### Step 1: Problem Diagnosis

Analyze the user's prompt and break down what they are *actually* dealing with. 
- Avoid vague labels. Split the problem into distinct operational fronts (e.g., *Visual Aesthetics*, *Conversion Copy*, *Tactile Polish*, *Offer Economics*).
- Highlight why generic defaults will fail for this specific problem.

---

### Step 2: Inventory Match & Skill Lineup

Scan the user's installed skills in `~/.gemini/config/skills/` (and active plugins) to find exact matches.

Present the proposed lineup as a clean table:

```markdown
### 🎯 Skill Concierge Diagnosis
[2-3 sentences diagnosing the exact operational problems]

---

### 🧰 Recommended Skills from Your Arsenal

| Recommended Skill | What It Will Do for You |
|---|---|
| **`[skill-1]`** | [Plain-English explanation of its exact role in this task] |
| **`[skill-2]`** | [Plain-English explanation of its exact role in this task] |
| **`[skill-3]`** | [Plain-English explanation of its exact role in this task] |
```

---

### Step 3: Interactive Steering & Customization

**MANDATORY GATE:** Do NOT immediately jump into building or generating output unless the user explicitly said *"run it"* or passed `--fast`.

Pause and ask:
1. **Exclusion / Swaps**: *"Do you want to use all of these, or would you like to exclude or swap any of them?"*
2. **Clarification**: Ask 1 specific context question that would change the output (e.g., target audience, aesthetic genre, or business goal).

#### Handling User Adjustments:
- If the user says **"Exclude [Skill X]"**: Drop it immediately and, if applicable, suggest 1–2 lightweight alternatives from their inventory.
- If the user says **"I want everything / looks good"**: Confirm the combined pipeline and advance immediately to Step 4.

---

### Step 4: Orchestrated Pipeline Execution

Once the skill lineup is approved by the user:
1. Print a visual pipeline diagram showing the execution order.
2. Formulate the final deliverables by strictly adhering to the combined rules of all chosen skills:
   - Apply copy rules (e.g., `sachinsflow` or `avoid-ai-writing`).
   - Apply design guidelines (e.g., `frontend-design` or `bento-grid-design`).
   - Apply micro-interaction polish (e.g., `make-interfaces-feel-better` or `cta-psychology`).
3. Deliver the final code, copy, or design artifact.
