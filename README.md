# Agent Skills

Skills that extend AI agents with specialized capabilities. Each skill is a directory with a `SKILL.md` file containing instructions for AI agents.

Skills follow the [Agent Skills open standard](https://agentskills.io) and work across Cursor, Claude Code, GitHub Copilot, and other compatible agents.

## Available Skills

### gh-pr-review

View and manage GitHub PR review comments from the terminal with structured JSON output.

```bash
npx skills add https://github.com/anuk909/Skills/tree/main/gh-pr-review
```

**Features:**

- View inline review comments and threads
- Reply to and resolve review threads
- Create and submit PR reviews with inline comments
- Structured JSON output for LLM workflows

**Requires:** [GitHub CLI extension](https://github.com/agynio/gh-pr-review) - `gh extension install agynio/gh-pr-review`

[Full documentation →](gh-pr-review/SKILL.md)

### git-worktree-workflow

Work on multiple feature branches simultaneously using git worktrees with isolated IDE sessions.

```bash
npx skills add https://github.com/anuk909/Skills/tree/main/git-worktree-workflow
```

**Features:**

- Create isolated worktrees for feature branches
- Preserve session history per feature
- Switch between features without stashing
- Each worktree gets its own IDE window

[Full documentation →](git-worktree-workflow/SKILL.md)

## Installation

```bash
npx skills add https://github.com/anuk909/Skills/tree/main/<skill_name>
```

Replace `<skill_name>` with `gh-pr-review` or `git-worktree-workflow`.

## Learn More

- [Agent Skills Specification](https://agentskills.io/specification)
- [Agent Skills Documentation](https://agentskills.io)
