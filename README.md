# Coding Skills

Reusable AI agent skills for software development workflows.

## Skills

| Skill | Purpose | Trigger phrases |
|---|---|---|
| **ci-detective** | Investigate CI failures by cross-referencing against other recent runs to determine if failures are pre-existing or introduced by the PR | "investigate CI failure", "is this test flaky", "why is this test failing", "ci detective" |
| **coordinating-agents** | Coordinate a task between independent agents through a directory under `.git`, Slack, or an existing Narwhal conversation. Track requests and review evidence without asking the user to relay messages. | "coordinate the task with <name>", "coordinate with Astra", "coordinate over Slack", "coordinate in Narwhal", "hand this off to Codex" |
| **pr-lawyer** | Address PR review comments by fixing valid feedback, challenging debatable ones with a reasoned argument, or deferring valid findings that do not belong in the PR to one follow-up issue | "address PR comments", "respond to review", "challenge this comment", "fight back on review", "pr lawyer" |
| **pr-nurse** | Monitor CI builds and merge conflicts for a PR, diagnose failures, merge main, and push fixes | "nurse this PR", "check CI", "fix the build", "why is CI failing", "resolve conflicts" |
| **pr-reviewer** | Adversarial review pinned to an exact PR revision: one self-challenging reviewer by default, three independent reviewers and an assessor for consequential changes (or `--staged`), a full first review, and follow-ups scoped to the delta since the last reviewed head (`--since` selects a baseline; `--full` repeats the full review) | "review this PR", "adversarial review", "deep PR review", "audit this pull request", "pr reviewer" |
| **pr-scribe** | Generate a concise PR description from a GitHub pull request diff | "describe this PR", "add PR description", "fill in PR body", "summarize PR changes" |
| **the-mister** | Plan an implementation as a DAG and dispatch every node to a cheaper subagent by difficulty (Opus/Sol, Sonnet/Terra, Haiku/Luna), with all git operations always on Haiku/Luna; the mister only orchestrates and verifies | "orchestrate this", "plan and delegate", "use the squad", "mister", "ask the mister", "delegate to cheaper models" |

## Platform Support

These skills work with multiple AI coding agents. The repo includes symlinks for automatic discovery:

| Platform | Discovery path | How to install |
|---|---|---|
| **Claude Code** | `.claude/skills/` | Clone repo, or install as plugin |
| **GitHub Copilot** | `.github/skills/` | Clone repo into your project |
| **OpenAI Codex** | `.agents/skills/` | Clone repo into your project |
| **Gemini CLI** | `.gemini/skills/` or `.agents/skills/` | Clone repo, or install as extension |

All four paths are symlinks to the canonical `skills/` directory, so skills stay in sync.

## Quick Start

### Option 1: Clone into your project

```bash
git clone https://github.com/mdelapenya/coding-skills.git
```

The symlinks inside the repo handle platform discovery automatically.

### Option 2: Copy skills to your agent's discovery path

**macOS / Linux:**

```bash
# For Claude Code
cp -r skills/* ~/.claude/skills/

# For Copilot
cp -r skills/* .github/skills/

# For Codex
cp -r skills/* .agents/skills/

# For Gemini CLI
cp -r skills/* .gemini/skills/
```

**Windows (PowerShell):**

```powershell
Copy-Item -Recurse skills\* "$env:USERPROFILE\.claude\skills\"
```

### Option 3: Symlink for single source of truth

**macOS / Linux:**

```bash
REPO=/path/to/coding-skills/skills

# Claude Code (user-global)
ln -s $REPO/ci-detective ~/.claude/skills/ci-detective
ln -s $REPO/coordinating-agents ~/.claude/skills/coordinating-agents
ln -s $REPO/pr-lawyer ~/.claude/skills/pr-lawyer
ln -s $REPO/pr-nurse ~/.claude/skills/pr-nurse
ln -s $REPO/pr-reviewer ~/.claude/skills/pr-reviewer
ln -s $REPO/pr-scribe ~/.claude/skills/pr-scribe
ln -s $REPO/the-mister ~/.claude/skills/the-mister

# Agents used by the-mister (Claude Code reads ~/.claude/agents/ at session start)
mkdir -p ~/.claude/agents
ln -s $REPO/the-mister/agents/engineer.md ~/.claude/agents/engineer.md
ln -s $REPO/the-mister/agents/git-operator.md ~/.claude/agents/git-operator.md
ln -s $REPO/the-mister/agents/reviewer.md ~/.claude/agents/reviewer.md
ln -s $REPO/the-mister/agents/mechanic.md ~/.claude/agents/mechanic.md
ln -s $REPO/the-mister/agents/inspector.md ~/.claude/agents/inspector.md
ln -s $REPO/the-mister/agents/the-mister.md ~/.claude/agents/the-mister.md
```

**Windows (PowerShell):**

True symlinks require admin rights or Developer Mode. Use directory junctions instead — they don't need admin and the harness follows them transparently:

```powershell
$repo = "C:\path\to\coding-skills\skills"
$home_skills = "$env:USERPROFILE\.claude\skills"

foreach ($n in 'ci-detective','coordinating-agents','pr-lawyer','pr-nurse','pr-reviewer','pr-scribe','the-mister') {
    New-Item -ItemType Junction -Path (Join-Path $home_skills $n) -Target (Join-Path $repo $n)
}
```

### Option 4: Install with the skills CLI

The [skills CLI](https://github.com/vercel-labs/skills) installs skills for Claude Code, Codex, Cursor, Copilot, Gemini CLI and many other agents. This repository is listed at [skills.sh/mdelapenya/coding-skills](https://skills.sh/mdelapenya/coding-skills):

```bash
# All skills
npx skills add mdelapenya/coding-skills

# One skill
npx skills add mdelapenya/coding-skills --skill the-mister
```

As with Tessl, the-mister's `agents/` folder is copied with the skill but not installed as Claude Code agents; link them as in Option 3 if you want the shipped tool fences.

### Option 5: Install with Tessl

The skills are published to the Tessl registry as the plugin [`mdelapenya/coding-skills`](https://tessl.io/registry/mdelapenya/coding-skills), with its quality review, security scan and eval results. Tessl installs them for every agent it finds in the project (Claude Code, Codex, Cursor, Gemini CLI, Copilot):

```bash
# All skills, from the registry
tessl install mdelapenya/coding-skills

# Only some skills, straight from GitHub
tessl install github:mdelapenya/coding-skills --skill the-mister --skill pr-reviewer
```

A few things to know:

- The first `tessl install` in a repository also runs `tessl init`, which writes `tessl.json` and agent configuration files (`AGENTS.md`, `CLAUDE.md`, MCP settings for each agent).
- Skills are linked under a `tessl__` prefix, for example `.claude/skills/tessl__the-mister`.
- the-mister's agent definitions ship inside the skill, in `the-mister/agents/`, but Tessl does not install agents. Without them the skill falls back to `general-purpose` subagents, so its role fences become instructions only. To get the shipped agents, link them as in Option 3 from `.tessl/plugins/mdelapenya/coding-skills/skills/the-mister/agents/`, or install the repository as a Claude Code plugin.

## Repo Structure

```
coding-skills/
├── skills/                          # Canonical skill files
│   ├── ci-detective/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── github-actions.md
│   │       └── gitlab-ci.md
│   ├── coordinating-agents/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   │   ├── narwhal.md           # Peer handoffs in an existing conversation
│   │   │   ├── slack.md             # Slack transport
│   │   │   └── hosts.md             # Windows hosts and tested platforms
│   │   └── scripts/                 # post, watch, ack, lock (POSIX sh, run in busybox via Docker)
│   ├── pr-lawyer/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── github.md
│   │       └── gitlab.md
│   ├── pr-nurse/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── github.md
│   │       └── gitlab.md
│   ├── pr-reviewer/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── design.md
│   │       ├── gitlab.md
│   │       ├── passes.md
│   │       ├── publication.md
│   │       ├── report.md
│   │       ├── state.md
│   │       └── agents/
│   │           ├── claude-code.md
│   │           ├── codex.md
│   │           ├── copilot.md
│   │           ├── gemini.md
│   │           └── generic.md
│   ├── pr-scribe/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── biomelab.md
│   │       ├── github.md
│   │       └── gitlab.md
│   └── the-mister/
│       ├── SKILL.md
│       ├── agents/                  # Claude Code agent definitions, listed in .claude-plugin/plugin.json
│       │   ├── engineer.md          # Hard and Medium nodes
│       │   ├── git-operator.md      # every Git node
│       │   ├── mechanic.md          # Easy nodes
│       │   ├── inspector.md         # independent acceptance checks
│       │   ├── reviewer.md          # read-only whole-change review (step 7)
│       │   └── the-mister.md        # optional no-Bash orchestrator (context: fork)
│       └── references/
│           ├── commit.md
│           ├── evidence.md
│           ├── peers.md
│           ├── review.md
│           ├── plan-and-orders.md
│           └── agents/
│               ├── claude-code.md
│               ├── codex.md
│               └── generic.md
├── .agents/skills -> ../skills      # Codex + Gemini CLI
├── .claude/skills -> ../skills      # Claude Code
├── .github/skills -> ../skills      # Copilot
├── .gemini/skills -> ../skills      # Gemini CLI
├── .claude-plugin/
│   └── plugin.json                  # Claude Code plugin manifest
├── .tessl-plugin/
│   └── plugin.json                  # Tessl plugin manifest (content: skills/)
├── tessl.json                       # links the repository to its Tessl project
├── evals/                           # Tessl eval scenarios: task, inputs, weighted rubric
├── scripts/                         # repository tooling (agent preamble sync)
├── tests/                           # tooling tests and the-mister A/B cases
├── gemini-extension.json            # Gemini CLI extension manifest
└── README.md
```

## License

MIT
