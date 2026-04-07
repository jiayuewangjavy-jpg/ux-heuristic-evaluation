# UX Heuristic Evaluation Skill

A Claude Code skill that performs systematic usability evaluations using Jakob Nielsen's 10 usability heuristics, supplemented by auto-detected domain-specific modules. Produces a structured markdown report with severity ratings, specific findings, and prioritized actions.

## What It Does

When you ask Claude Code to evaluate, review, audit, or critique a UI, this skill:

1. **Detects your input type** -- screenshots, code files, Figma URLs, or a combination
2. **Auto-enables relevant modules** based on what it sees (e.g., charts trigger the Data Visualization module)
3. **Runs all 10 Nielsen heuristics** plus active supplementary modules
4. **Writes a structured report** to a markdown file in your project root
5. **Prints a summary** with rating tally, priority actions, and suggested next steps

### Supported Inputs

| Input | What gets evaluated |
|---|---|
| Screenshot / image | Visual hierarchy, layout, labeling, control placement |
| Code file (HTML, JSX, TSX, etc.) | Interaction logic, states, constraints, accessibility attributes |
| Both | Code for interaction analysis, screenshot for visual judgment |
| Figma URL | Retrieves design via MCP tools, treats as screenshot + code context |
| Multi-step screenshots | User flow evaluation (e.g., drill-down sequences, onboarding flows) |

### How to Trigger

Say any of these to Claude Code:
- "Run a UX evaluation on this page"
- "Review this UI"
- "Evaluate the usability of this dashboard"
- "Critique this design"
- Provide a screenshot and ask for feedback

## Modules

### Core: Nielsen's 10 Heuristics (always active)

| # | Heuristic |
|---|---|
| 1 | Visibility of System Status |
| 2 | Match Between System and Real World |
| 3 | User Control and Freedom |
| 4 | Consistency and Standards |
| 5 | Error Prevention |
| 6 | Recognition Rather Than Recall |
| 7 | Flexibility and Efficiency of Use |
| 8 | Aesthetic and Minimalist Design |
| 9 | Help Users Recognize, Diagnose, and Recover from Errors |
| 10 | Help and Documentation |

### Supplementary: Data Visualization (auto-detected)

Activates when the UI contains charts, graphs, KPIs, dashboards, data tables, progress bars, sparklines, or gauges.

| # | Heuristic |
|---|---|
| DV-1 | Control Ordering Follows Cognitive Flow |
| DV-2 | Interdependent Controls Are Visually and Logically Linked |
| DV-3 | Chart Type Matches Data Semantics |
| DV-4 | Data Density Is Appropriate |
| DV-5 | Filter and Display Controls Are Distinguishable |
| DV-6 | Empty and Edge States Are Handled |

### Supplementary: Accessibility (always active)

Defaults to WCAG AA. Escalates to AAA when you request it or when the product targets the general public, healthcare, or government.

| # | Heuristic |
|---|---|
| A11Y-1 | Color Contrast |
| A11Y-2 | Text and Target Sizing |
| A11Y-3 | Keyboard Navigation |
| A11Y-4 | Labels and Descriptions |
| A11Y-5 | State Communication |

## Rating Scale

Each finding receives one of these ratings:

| Rating | Meaning | Action |
|---|---|---|
| **Critical** | Prevents task completion or causes serious data misunderstanding | Must fix before release |
| **Major** | Significant friction or confusion; users can work around it but will struggle | Should fix -- high priority |
| **Minor** | Noticeable annoyance but users can complete their task | Fix when possible |
| **Good** | Heuristic is well-handled; note what works so it's preserved | No action needed |
| **Needs Manual Review** | Cannot verify from provided input | Verify in live product |
| **N/A** | Heuristic does not apply to this UI | No action needed |

### Severity Guidelines

- **User impact over aesthetics** -- a functional but imperfect UI is less severe than a polished UI that misleads
- **Frequency matters** -- an issue on every interaction is more severe than a rare edge case
- **User profile matters** -- what's critical for a novice may be minor for a daily power user
- **Incomplete is not broken** -- placeholders and stubs are noted but not penalized as design flaws

## File Structure

```
ux-heuristic-evaluation/
  SKILL.md                              # Skill definition and evaluation instructions
  README.md                             # This file
  references/
    nielsen-10-heuristics.md            # Detailed checklist for the core 10 heuristics
    data-viz-heuristics.md              # Data visualization module (DV-1 through DV-6)
    accessibility-heuristics.md         # Accessibility module (A11Y-1 through A11Y-5)
    severity-scale.md                   # Rating scale definitions
```

## Installation

### Prerequisites

- **Claude Code CLI** installed and working on your machine.
- A **terminal** (Terminal on macOS, any terminal emulator on Linux, or Git Bash / WSL on Windows).

### Step-by-step setup

#### 1. Create the skills directory (if it doesn't exist)

```bash
mkdir -p ~/.claude/skills
```

#### 2. Clone the skill

```bash
git clone https://github.com/jiayuewangjavy-jpg/ux-heuristic-evaluation.git ~/.claude/skills/ux-heuristic-evaluation
```

#### 3. Verify the folder structure

```bash
ls ~/.claude/skills/ux-heuristic-evaluation/
```

You should see:

```
README.md    SKILL.md    references/
```

#### 4. Start Claude Code

```bash
cd /path/to/your/project
claude
```

Claude Code automatically discovers skills in `~/.claude/skills/`.

### How to verify it's working

Try any of these prompts:

- Paste a screenshot of any UI and say: **"Evaluate this UI"**
- Point to a file: **"Run a UX evaluation on index.html"**
- Provide a Figma URL: **"Review the usability of this design: [Figma URL]"**

### Uninstalling

```bash
rm -rf ~/.claude/skills/ux-heuristic-evaluation
```
