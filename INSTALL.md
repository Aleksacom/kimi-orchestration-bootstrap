# Installation walkthrough

Full step-by-step from zero to a framework-ready project. Total time: 15–25 minutes.

## Prerequisites

You need:

1. **Kimi CLI installed and authenticated.** Check by running `kimi --version` in a terminal. If not installed, see [Kimi CLI docs](https://github.com/MoonshotAI/kimi-cli).

2. **Git installed.** Check with `git --version`. If not installed, get it from [git-scm.com](https://git-scm.com).

3. **A project folder.** Either:
   - A new empty folder, or
   - An existing project folder (bootstrap is safe to add — it won't touch existing code)

4. **(Optional) Claude Code installed with a Pro/Max subscription.** Required only if you want the `make consult` deep-query feature.

5. **(Optional) A GitHub account.** Required only if you want to push to a remote.

## Step 1 — Open Kimi CLI in your project folder

```bash
cd ~/path/to/your/project
kimi
```

If the folder has no git repo yet, Kimi may warn you. That's fine — the bootstrap handles `git init` for you.

## Step 2 — Copy the setup prompt

Open [setup-prompt.md](setup-prompt.md) in this repo. Copy **everything inside the large code block** (between the triple backticks).

That code block is the entire setup prompt — discovery questions, preset logic, file templates, and verification instructions.

## Step 3 — Paste as your first message

In your Kimi CLI session, paste the entire prompt as a single message and press enter.

Kimi should respond with **Batch 1** of the discovery questions (Q1–Q4). If it doesn't, your message was probably truncated — paste again.

## Step 4 — Answer the 12 questions

Three batches of 4 questions each. Take your time. The answers determine which preset and files Kimi creates.

### Batch 1 — Project basics

Kimi asks Q1–Q4. Example session:

```
Q1: One-sentence description of what this project does.
You: A web scraper that monitors product prices on Amazon and sends Telegram alerts.

Q2: Solo developer, small team (2–5), or larger?
You: Solo.

Q3: Internal tool, public/shipped product, or learning project?
You: Internal tool, just for me.

Q4: Any code already exists in this folder, or starting from empty?
You: Starting from empty.
```

### Batch 2 — Technical context

Kimi asks Q5–Q8 after batch 1 is complete:

```
Q5: Primary language/stack?
You: Python.

Q6: Deployment target?
You: Local only for now, maybe a VPS later.

Q7: External APIs or paid keys?
You: Telegram Bot API, no paid keys.

Q8: User data, payments, PII, compliance concerns?
You: None.
```

### Batch 3 — Workflow preferences

```
Q9: AI for most implementation, or AI as helper?
You: AI for most implementation.

Q10: Want a `make consult` command for Claude Opus deep queries?
You: Yes, I have Claude Code with a Max subscription.

Q11: Existing conventions to enforce?
You: Defaults are fine.

Q12: Cron jobs, dashboards, webhooks, background services?
You: Cron job to check prices every hour. No dashboard yet.
```

## Step 5 — Approve the preset

Kimi recommends one preset (Light/Standard/Collaborative/High-Stakes) with reasoning.

For the example above, expect **Standard** — solo, shipping-ish, moderate complexity.

Reply with `approve` (or override with `Use Light instead` / `Use Collaborative instead` if you disagree).

## Step 6 — Watch files being created

Kimi creates files one at a time, announcing each before writing it. Expect to see something like:

```
Creating AGENTS.md...
Creating docs/orchestration/playbook.md...
Creating docs/orchestration/conventions.md...
...
```

For Standard preset with `make consult` and cron-related work, expect 14–18 files total.

## Step 7 — Git and GitHub setup

After files are written, Kimi will:

1. Check if the folder is a git repo. If not, run `git init`.
2. Ask if you have a GitHub remote.
3. If not, walk you through creating one. Two options:
   - **gh CLI:** `gh repo create yourname/your-project --private --source=. --remote=origin --push`
   - **Web flow:** Create the repo on github.com, then `git remote add origin git@github.com:yourname/your-project.git`
4. Stage all files: `git add -A`
5. Initial commit: `git commit -m "chore: bootstrap project with orchestration framework"`
6. Push: `git push -u origin main`

If the post-merge hook applies (you mentioned dashboard/services in Q12), Kimi also installs it:

```bash
cp scripts/post-merge.sh .git/hooks/post-merge
chmod +x .git/hooks/post-merge
```

## Step 8 — Verification test (the critical step)

After files exist and git is set up, Kimi will instruct you to run the verification test:

1. **Close the current Kimi session.** Type `/exit` or close the terminal.
2. **Open a brand-new Kimi session** in the same folder.
3. **As your first message**, request a small non-trivial change. Examples:
   - For a Python project: *"Add a hello world script to scripts/"*
   - For a Node project: *"Add a placeholder index.html with a header"*
   - For any project: pick the smallest useful thing that creates a new file

### Expected response

Kimi's first response should be:

```
Classifying: [request]. Diff estimate: ~X lines. New files: yes. 
New behavior: yes. New dependencies: no.

Decision: NON-TRIVIAL — new file + new behavior.

Entering PP1. I will NOT edit files until you ratify.
[PP1 plan]
```

Files should NOT be edited yet. Kimi should stop and wait for your ratification.

### If the test passes

Reply with `ratify` or `approve` to let Kimi proceed. Watch it execute through the gates. When it merges, your project is bootstrap-ready. Start using it.

### If the test fails

If Kimi just starts editing files without classifying first, AGENTS.md isn't being auto-loaded OR the imperative wording isn't sharp enough.

Two debugging steps:

1. **Confirm AGENTS.md is loading.** Ask Kimi: *"Did you auto-load AGENTS.md at the start of this session? If yes, summarize what it says."* If yes → file loads, content needs sharpening. If no → file isn't being found (check it's at the project root, not in a subfolder).

2. **Report the failure.** [Open an issue](https://github.com/Aleksacom/kimi-orchestration-bootstrap/issues/new) with:
   - Your `AGENTS.md` content
   - The change request you sent
   - What Kimi did instead of classifying
   - Your Kimi CLI version (`kimi --version`)

The kit improves by learning from real failures.

## Troubleshooting

### Kimi doesn't read the entire setup prompt

Kimi CLI has a context limit. If the prompt is truncated, Kimi may skip discovery and start creating files prematurely.

Fix: paste the prompt in chunks if needed, or use `claude -p` to pre-process the setup prompt into a smaller version. For most projects the full prompt fits in one message.

### Kimi creates files but they're empty or partial

Network hiccup or token limit on a specific file. Tell Kimi: *"Re-write `[filename]` with the complete content per the template in the setup prompt."*

### `make consult` hangs indefinitely

Likely env-var pollution from your `.env` file. Check that the `Makefile` consult target uses `env -i` to sanitize the subprocess environment. If not, fix it manually:

```makefile
consult:
	@env -i HOME="$$HOME" PATH="$$PATH" claude --model opus -p "$$(q)"
```

### Verification test fails on a fresh session

See "If the test fails" in Step 8 above.

### Post-merge hook doesn't fire

Check it's executable:

```bash
ls -la .git/hooks/post-merge
chmod +x .git/hooks/post-merge
```

Some git GUI tools strip executability — re-applying `chmod +x` fixes it.

## After bootstrap — your first real sub-phase

The framework is live. From now on, when you want to make any change to your project:

1. Open Kimi CLI in the folder
2. State your intent in plain English (*"Add a price-history graph to the dashboard"*)
3. Kimi classifies, plans, asks ratification questions, stops
4. You ratify
5. Kimi implements through gates
6. You approve push + merge

The framework runs itself. You just steer.

## Updating the kit on existing bootstrapped projects

When a new failure mode is discovered and this repo updates the setup prompt or AGENTS.md template, propagate to your existing projects:

1. Diff your project's `AGENTS.md` against the latest template in this repo
2. Apply changes as a proper sub-phase (`chore/update-agents-md`) — don't edit directly on main
3. Run the verification test again after merge

## Companion repos

| Tool you use | Repo |
|--------------|------|
| Kimi CLI | This one |
| Claude Code | [claude-code-orchestration-agents](https://github.com/Aleksacom/claude-code-orchestration-agents) |
| Other AI tools (Cursor, Aider, ChatGPT) | [ai-orchestration-framework](https://github.com/Aleksacom/ai-orchestration-framework) |

Same mental model across all three.
