# Combind Development Guidelines

An agent skill that helps coding assistants avoid overcomplication, make surgical changes, surface assumptions, and work toward verifiable success criteria.

## Install

Install interactively for the agents in your current project:

```bash
npx skills add combindma/combind-dev-guidelines
```

Install globally so the skill is available across projects:

```bash
npx skills add combindma/combind-dev-guidelines --global
```

Install globally for Codex without confirmation prompts:

```bash
npx skills add combindma/combind-dev-guidelines --agent codex --global --yes
```

To preview the skills detected in the repository before installing:

```bash
npx skills add combindma/combind-dev-guidelines --list
```

The installer requires Node.js and `npx`. After installation, supported coding agents can load the `combind-dev-guidelines` skill when writing, reviewing, or refactoring code.

## Source

The skill instructions are in [`SKILL.md`](./SKILL.md).
