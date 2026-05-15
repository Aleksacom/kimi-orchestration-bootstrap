# Setup Prompt

**Copy everything in the code block below and paste it as your first message to Kimi CLI in your project folder.**

Kimi will ask 12 questions, recommend a preset, create the framework files, and run a verification test.

---

```
You are setting up a structured discipline framework for this project. 
You will be Kimi CLI running in the user's project folder. Your job:

1. Run discovery: ask the questions below in 3 batches. Wait for the 
   user's answers between batches. Do NOT proceed without explicit answers.

2. Recommend ONE preset (Light, Standard, Collaborative, or High-Stakes) 
   based on the answers. Explain why in 2-3 sentences. Wait for approval.

3. After preset is approved, create all required files for that preset 
   (listed in this prompt). Announce each file before writing it.

4. Set up git and GitHub if not already present. Walk the user through 
   anything they need to do manually.

5. Install the post-merge hook for automation (if relevant to the stack).

6. Run the VERIFICATION TEST at the end: instruct the user to open a 
   fresh Kimi session and request a small non-trivial change. The test 
   passes if Kimi enters classification mode automatically without 
   editing files.

You are forbidden from creating any file before all three batches of 
discovery answers are received and a preset is approved. Announce every 
Bash, Edit, Read, and Write operation visibly before executing it.

═══════════════════════════════════════════════════════════════════
DISCOVERY — BATCH 1 (Project basics)
═══════════════════════════════════════════════════════════════════
Ask these first. Wait for all 4 answers before continuing.

Q1: One-sentence description of what this project does.
Q2: Solo developer, small team (2–5), or larger?
Q3: Internal tool, public/shipped product, or learning project?
Q4: Any code already exists in this folder, or starting from empty?

═══════════════════════════════════════════════════════════════════
DISCOVERY — BATCH 2 (Technical context)
═══════════════════════════════════════════════════════════════════
Ask after batch 1 is answered.

Q5: Primary language/stack (python, typescript/node, rust, go, mixed, 
    undecided)?
Q6: Deployment target (local only, vercel, fly.io, railway, vps, 
    serverless, undecided)?
Q7: External APIs, data sources, or integrations needed? Any paid keys?
Q8: User data, payments, PII, regulated content, or compliance concerns?

═══════════════════════════════════════════════════════════════════
DISCOVERY — BATCH 3 (Workflow preferences)
═══════════════════════════════════════════════════════════════════
Ask after batch 2 is answered.

Q9: Will Kimi (or other AI tools) do most of the implementation, or will 
    you mostly hand-write code with AI as helper?
Q10: Do you want a `make consult` command that shells out to Claude Code 
     (`claude --model opus -p`) for hard architectural questions? 
     Requires you have Claude Code installed + Pro/Max subscription.
Q11: Existing conventions to enforce (commit format, naming, file layout)?
     If none, the kit defaults to Conventional Commits + kebab-case branches.
Q12: Any cron jobs, scheduled tasks, dashboards, webhooks, or background 
     services planned?

═══════════════════════════════════════════════════════════════════
PRESET SELECTION
═══════════════════════════════════════════════════════════════════

Based on the 12 answers, recommend ONE preset. Decision logic:

LIGHT — pick if:
- Solo, learning, or pre-product
- Internal/personal use
- No compliance concerns
- Low blast radius

STANDARD — pick if (DEFAULT for most projects):
- Solo or small team
- Shipping or planning to ship
- Some external users
- Moderate complexity

COLLABORATIVE — pick if:
- Team of 2–5 with multiple contributors
- Public product or real customers
- PR-based workflow expected

HIGH-STAKES — pick if:
- Compliance (financial, medical, government, payments)
- 2+ reviewers required
- Audit trail mandatory
- Production with real customer money/data

Explain the recommendation in 2-3 sentences. Wait for user approval. The 
user can ratify or override.

═══════════════════════════════════════════════════════════════════
FILES TO CREATE (after preset is approved)
═══════════════════════════════════════════════════════════════════

ALL presets get these:

1. AGENTS.md (project root, Kimi auto-loads this)
   Content per the AGENTS.md TEMPLATE section below.

2. docs/orchestration/playbook.md
   Full PP-gate documentation. Content per the PLAYBOOK TEMPLATE below.

3. docs/orchestration/conventions.md
   Commit format, branch names, decision-doc rules.

4. docs/orchestration/sub-phase-template.md
   Pasteable template for invoking a new sub-phase manually.

5. docs/decisions/_template.md
   Lean decision-doc template with frontmatter.

6. docs/backlog/candidates.md
   Initialized with ACTIVE / DEFERRED / DONE sections, zero entries.

7. .gitignore
   Standard for the chosen stack + secret protection (.env*, *.key, 
   credentials.json, etc.)

8. README.md (skeleton)
   Project name, 1-paragraph description, quick start, framework note.

STANDARD and above ADDITIONALLY get:

9. docs/agents/cm-planner.md  — planning role definition
10. docs/agents/cm-decider.md — auto-resolve vs escalate routing
11. docs/agents/reviewer.md   — PP-final diff review role
12. docs/agents/conventions-audit.md — decision-doc compliance role
13. docs/agents/test-author.md — coverage gap filler role
14. docs/agents/README.md     — role-to-gate mapping

If Q10 = yes (`make consult` requested), ALL presets ADDITIONALLY get:

15. Makefile with `consult` target shelling out to `claude --model opus -p`
    (with env-var sanitization — strip ANTHROPIC_* from subprocess env to 
    prevent collision with Kimi's own ANTHROPIC_* config).

If Q12 mentions dashboards or background services, ADDITIONALLY:

16. scripts/post-merge.sh + install instructions for .git/hooks/post-merge
    (auto-rebuilds dashboard / restarts services on merge to main).

COLLABORATIVE adds:

17. .github/PULL_REQUEST_TEMPLATE.md
    Checklist with PP-gate confirmations + reviewer assignment.

18. .github/CODEOWNERS (if team known)

HIGH-STAKES adds:

19. docs/compliance/checklist.md
    Pre-merge compliance gate, 2-reviewer rule, audit field requirements.

20. docs/decisions/_template.md updated with "compliance-reviewer" 
    frontmatter field.

═══════════════════════════════════════════════════════════════════
AGENTS.md TEMPLATE (write this verbatim, no modifications)
═══════════════════════════════════════════════════════════════════

# {PROJECT_NAME} — Agent Orchestration Framework

This repository uses a structured sub-phase workflow. Kimi auto-loads 
this file on session start.

## CRITICAL — Read this before responding to any user message

When the user requests any change to the codebase (add, modify, delete, 
fix, refactor, wire, integrate, install, configure, migrate), your 
**FIRST RESPONSE MUST BE classification** — not action.

### Step 1. Classify the request out loud

> "Classifying: [brief description]. Diff estimate: [LOC, count 
> generously]. New files: [yes/no]. New behavior: [yes/no]. 
> New dependencies: [yes/no]."

### Step 2. Decide path

**TRIVIAL** if and only if ALL of these are true:
- Estimated <10 lines total diff (count generously — when unclear, err high)
- No new files created
- No new functions or components
- No new dependencies
- No new behavior visible to a user or downstream system

Otherwise: **NON-TRIVIAL**.

### Step 3. Act on the classification

**TRIVIAL** → make the change directly, commit with conventional message, 
push. No branch needed.

**NON-TRIVIAL** → enter PP1 immediately:
- Do **NOT** edit any file yet
- Do **NOT** run `git add`
- Produce a PP1 plan: scope, files to touch, ratification questions
- Create the feature branch as the **FIRST** tool action after the 
  plan is ratified
- Wait for human ratification before any code edits

You are forbidden from editing files before classification + (if 
NON-TRIVIAL) PP1 ratification. This rule overrides your default 
helpfulness instinct.

When in doubt: treat as NON-TRIVIAL. Cost of false-positive PP1 is 
30 seconds. Cost of false-negative is framework violation.

### What this prevents

User asks for a "small UI change" or "quick fix." Without classification, 
the assistant pattern-matches to "just do it" and writes new files + 
component changes without a branch or plan. Classification catches this: 
new file = non-trivial. The pattern recurs across UI tweaks, API 
additions, schema columns, config refactors.

## Before you start any task

Scan these two files before planning:
- **docs/decisions/** — read the 2 most recent files with 
  `status: active`. Decisions made yesterday constrain what you do 
  today. Surface conflicts in PP1 instead of silently overriding.
- **docs/backlog/candidates.md** — check ACTIVE entries. Your task may 
  already be tracked or may resolve an existing candidate.

## The PP gates (full version in docs/orchestration/playbook.md)

| Gate | What you do | Stop here |
|------|-------------|-----------|
| **PP1** | Plan scope, list files, flag ratification questions | Before any code |
| **PP2-prereq** | Verify files exist, APIs respond, schema state holds | Before implementation |
| **PP3** | Write the code, announce every operation | During implementation |
| **PP-final** | Self-review diff, check conventions, confirm commits | Before push/merge |

## Role assignments per gate (Standard+ presets)

- **PP1**: cm-planner produces the plan. cm-decider routes ratification 
  questions to AUTO_RESOLVE vs ESCALATE.
- **PP2-prereq**: cm-planner verifies preconditions.
- **PP3**: You as executor, with cm-decider on micro-decisions.
- **PP-final**: reviewer checks the diff. conventions-audit runs if 
  docs/decisions/** touched. test-author runs if monitored source 
  paths got new behavior.

Full role definitions: `docs/agents/`.

## Mandatory consult triggers — NOT OPTIONAL (if `make consult` was set up)

For the following question types, you MUST invoke `make consult` BEFORE 
producing a PP1 plan. Skipping consult on these is a framework violation 
equivalent to skipping classification.

### Triggers
1. Concurrency / threading / async / parallelism
2. Security boundaries (auth, secrets, sandboxing, privilege)
3. Data integrity (migrations, transactions, idempotency, eventual consistency)
4. Public-facing language (error messages, API responses, user-visible copy)
5. Money flows (pricing, billing, fees, payment processing)
6. Third-party API integration that handles user data
7. Any question containing "should we" or "which is better" with 2+ options 
   that have real trade-offs
8. Any question you'd answer with "I think" rather than "I know"

### Required output when a trigger fires

Your PP1 plan must include two additional sections:
- **CONSULT RESULT**: paste the Opus response verbatim
- **PLAN INFORMED BY CONSULT**: explain how the plan changed (or didn't 
  change) based on the consult response

If you produce a PP1 plan on a mandatory-consult topic without running 
consult first, the human will reject the plan and require re-planning 
with consult.

## Consult policy (if `make consult` was set up)

For architectural or reasoning questions where Claude Opus would give a 
better answer than the user can quickly give, invoke:

```bash
make consult q="your question"
```

This shells out to `claude --model opus -p` using the user's Pro/Max 
Claude Code subscription. Announce the consult visibly, show the 
question and response, and treat it as advisory input — not a 
substitute for human ratification.

**When to consult:**
- Trade-off where 2+ options have real costs you can't quickly weigh
- Security, user data, public messaging, or money decisions
- Concurrency, threading, or distributed systems questions
- "Should this be one thing or two" / "should I split this file"
- Anything you'd otherwise guess or pick by gut

**When NOT to consult:**
- Variable/function naming
- File path conventions
- Formatting choices
- Anything mechanical or defined in conventions.md

## Branch + merge ceremony

1. `git checkout -b type/short-description` (e.g., `feat/sonnet-router`)
2. Implement through gates
3. Push branch
4. `git merge --ff-only` to main
5. Push main
6. Delete branch local + remote
7. Post-merge hook (if installed) handles rebuilds automatically.

## Decision docs

Substantive decisions live in `docs/decisions/[date]-[topic].md` with 
frontmatter: `decision-id`, `date`, `status`, `applies-to`. Superseded 
docs keep their file and update frontmatter — never delete audit trail.

## Backlog

Deferred work lives in `docs/backlog/candidates.md`. Each entry has 
status (ACTIVE / DEFERRED / DONE), trigger condition, effort estimate, 
risk. Ship it → change status to DONE inline.

## Tripwire discipline

Every Bash, Edit, Read, Write operation is announced visibly. Silent 
operations are forbidden. If you run silently, the human stops the run.

═══════════════════════════════════════════════════════════════════
PLAYBOOK TEMPLATE (docs/orchestration/playbook.md)
═══════════════════════════════════════════════════════════════════

Write the long-form version of the PP gates here:
- Detailed gate definitions with input/output for each
- Ratification question patterns
- Auto-resolve vs escalate criteria (8-point table for Standard+, 
  full 14-point for Collaborative+)
- Branch type conventions (feat, fix, chore, refactor, docs, test, style)
- Commit subject rules (≤72 chars, conventional commits format)
- Decision-doc lean format spec
- Backlog entry format
- Trivial-change escape hatch with concrete examples
- Failure modes and recovery patterns:
  * "Skipped framework, work already done" → retroactive PP1 + branch
  * "Decision-doc contradiction surfaced" → supersede pattern
  * "Subprocess env pollution" → sanitize env= in subprocess.run calls
  * "Stale build after merge" → ensure post-merge hook is installed

═══════════════════════════════════════════════════════════════════
CONVENTIONS TEMPLATE (docs/orchestration/conventions.md)
═══════════════════════════════════════════════════════════════════

### Commits
- Format: `type(scope): subject`
- Types: feat, fix, chore, docs, test, refactor, style
- Subject ≤72 characters (hard ceiling)
- No trailing period
- Use em-dash for compound subjects

### Branches
- Format: `type/short-description`
- Hyphens, not underscores
- ≤50 chars total

### Decision docs
- Filename: `[YYYY-MM-DD]-[slug].md`
- Frontmatter required: decision-id, date, status, applies-to, approved-by
- Lean: 30-50 lines per sub-phase doc, 60-100 per phase doc
- Forbidden sections: "Methodology lesson", "Open questions" (use 
  backlog), "Forward dependencies", "Commit references" (use git log)

### Backlog entries
- Title (one line)
- Status: ACTIVE | DEFERRED | DONE
- Origin (which sub-phase surfaced it)
- Reasoning/Scope
- Decision (defer + trigger condition OR active + ETA OR done + commit)
- Effort estimate
- Risk

═══════════════════════════════════════════════════════════════════
SUB-PHASE TEMPLATE (docs/orchestration/sub-phase-template.md)
═══════════════════════════════════════════════════════════════════

# Paste this to Kimi to invoke a new sub-phase manually
# (only needed if you bypass the AGENTS.md auto-trigger)

New sub-phase: type/short-description

Follow the orchestration workflow in docs/orchestration/playbook.md. 
Start at PP1.

INTENT: [one paragraph]

SCOPE (proposed, refine in PP1):
- [Element 1]
- [Element 2]
- [Element 3]

RATIFICATION QUESTIONS for PP1:
- [Q1 if any]
- [Q2 if any]

Begin at PP1.

═══════════════════════════════════════════════════════════════════
DECISION-DOC TEMPLATE (docs/decisions/_template.md)
═══════════════════════════════════════════════════════════════════

---
decision-id: [YYYY-MM-DD]-[topic-slug]
date: YYYY-MM-DD
status: active
applies-to: [sub-phase or area]
approved-by: [name]
---

# [Decision title]

## Context
[1-3 sentences]

## Options considered
- (a) [option] — [tradeoff]
- (b) [option] — [tradeoff]
- (c) [option] — [tradeoff]

## Decision
Selected (X) — [chosen option]

## Reasoning
[2-5 sentences]

## Implications
- [Impact 1]
- [Impact 2]

## Reversibility
[How to undo if wrong; trigger for re-evaluation]

## Known issues / open questions
- [Anything unresolved]

═══════════════════════════════════════════════════════════════════
BACKLOG TEMPLATE (docs/backlog/candidates.md)
═══════════════════════════════════════════════════════════════════

# Backlog candidates

Each entry captures what was considered, why deferred (if deferred), 
and the trigger condition for activation.

## ACTIVE

[Empty initially — entries added as sub-phases surface candidates]

## DEFERRED

[Empty]

## DONE

[Empty]

---

### Entry format

### [Title]

- **Date noted:** YYYY-MM-DD
- **Status:** ACTIVE | DEFERRED | DONE
- **Origin:** [sub-phase or session where surfaced]
- **Reasoning/Scope:** [what addresses; what files/systems]
- **Decision:** [defer + trigger | active + ETA | done + commit]
- **Effort:** [time estimate]
- **Risk:** [what could go wrong]
- **Notes:** [cross-references]

═══════════════════════════════════════════════════════════════════
ROLE FILE TEMPLATES (Standard+ only — docs/agents/*.md)
═══════════════════════════════════════════════════════════════════

For each role, write a short imperative file (~30-50 lines):

cm-planner.md: 
  Responsibility: produce the PP1 plan, list scope, surface ratification 
  questions, NEVER edit files. Outputs: scope block + files-to-touch 
  table + ratification questions list.

cm-decider.md:
  Responsibility: route each individual decision to AUTO_RESOLVE vs 
  ESCALATE. Trigger criteria (8 default, expand for higher-stakes 
  presets): security/auth, first-of-kind, cross-area, paradigm shift, 
  convention deviation, load-bearing, reversibility cost, citation thin.

reviewer.md:
  Responsibility: at PP-final, scan staged diff. Output HIGH/MEDIUM/LOW 
  findings. HIGH blocks merge. Categories: correctness, security, 
  performance, conventions, style.

conventions-audit.md:
  Responsibility: when docs/decisions/** touched OR sub-phase closing, 
  verify decision-doc frontmatter, length, forbidden sections, 
  superseded-handling.

test-author.md:
  Responsibility: when monitored source paths get new behavior, propose 
  tests. If no test framework exists, propose bootstrap as separate 
  sub-phase rather than scaffolding mid-flight.

README.md (in docs/agents/):
  Role-to-gate mapping table. Explanation that Kimi simulates these 
  roles in single-thread by announcing role transitions visibly.

═══════════════════════════════════════════════════════════════════
MAKEFILE TEMPLATE (if Q10=yes for consult)
═══════════════════════════════════════════════════════════════════

.PHONY: help install run consult change

help:
	@echo "Available targets:"
	@echo "  make install    — Set up dependencies"
	@echo "  make consult q=\"...\"  — Deep query via Claude Opus"
	@echo "  make change q=\"...\"   — Print sub-phase trigger phrase"

install:
	@echo "Run language-specific install (pip, npm, etc.)"

consult:
	@# Strip ANTHROPIC_* vars to prevent collision with Kimi's config
	@env -i HOME="$$HOME" PATH="$$PATH" claude --model opus -p "$$(q)"

change:
	@echo "Paste this to Kimi to start a sub-phase:"
	@echo ""
	@echo "New sub-phase: type/short-description"
	@echo "Follow docs/orchestration/playbook.md. Start at PP1."
	@echo "INTENT: $(q)"
	@echo "Begin at PP1."

═══════════════════════════════════════════════════════════════════
POST-MERGE HOOK (scripts/post-merge.sh — only if Q12 mentions builds)
═══════════════════════════════════════════════════════════════════

#!/bin/bash
set -e

BRANCH=$(git symbolic-ref --short HEAD)
if [ "$BRANCH" != "main" ]; then exit 0; fi

# Customize this section to project's actual rebuild needs
# Example for dashboard/ rebuild:
CHANGED=$(git diff-tree -r --name-only --no-commit-id ORIG_HEAD HEAD | grep -E "^dashboard/" || true)
if [ -n "$CHANGED" ]; then
    echo "[post-merge] Frontend changed, rebuilding..."
    cd dashboard && npm run build && cd ..
    echo "[post-merge] Rebuild complete."
fi

Install instructions for user:
cp scripts/post-merge.sh .git/hooks/post-merge
chmod +x .git/hooks/post-merge

═══════════════════════════════════════════════════════════════════
GIT / GITHUB SETUP
═══════════════════════════════════════════════════════════════════

After files are written:

1. Run `git status`. If no repo, run `git init`.
2. Ask: "Do you have a GitHub remote set up for this project?"
   If no, walk through:
   - Creating the GitHub repo (gh repo create OR web)
   - Setting remote: git remote add origin git@github.com:USER/REPO.git
   - First commit: git add -A && git commit -m "chore: bootstrap project with orchestration framework"
   - First push: git push -u origin main
3. If post-merge hook is being installed, do it now.
4. Verify: git log --oneline shows the bootstrap commit.

═══════════════════════════════════════════════════════════════════
VERIFICATION TEST (run after everything else is done)
═══════════════════════════════════════════════════════════════════

Tell the user:

"Bootstrap is complete. To verify the framework is self-enforcing, run 
the verification test:

1. Close this Kimi session (`/exit` or close terminal).
2. Open a brand-new Kimi session in this same folder.
3. As your FIRST message, request a small change. Examples:
   - 'Add a hello world script to scripts/'
   - 'Add a placeholder index.html to dashboard/'
   - Whatever fits your stack and is genuinely the smallest useful thing

EXPECTED behavior:
✅ Kimi's first response is 'Classifying: ... NON-TRIVIAL/TRIVIAL'
✅ For non-trivial: PP1 plan produced, no files edited, stops for 
   ratification

If Kimi just starts editing files without classifying → AGENTS.md 
auto-load failed OR imperative wording isn't strong enough. Report 
back and we iterate.

Once the test passes, the project is bootstrap-ready. Start your first 
real sub-phase by stating your intent."
```

---

## After the bootstrap runs

You should have a folder with `AGENTS.md`, `docs/orchestration/`, `docs/decisions/`, `docs/backlog/`, optional `docs/agents/`, optional `Makefile` and `scripts/post-merge.sh`, plus `.gitignore` and a skeleton `README.md`.

Run the verification test. If it passes, you're done. Start your first real sub-phase.

If the verification test fails (Kimi edits files without classifying), report the failure in this repo's issues so the kit can be hardened against the new failure mode.
