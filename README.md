

# Linus-Inspired Engineering Taste Skills

Behavioral guidelines for Claude Code, Codex, and Cursor inspired by Linus Torvalds' engineering taste: simple data structures, backward compatibility, pragmatic implementation, ruthless complexity reduction, and maintainable production-grade code.

English | [简体中文](./README.zh.md) | [Examples](./EXAMPLES.md)

## The Problems

LLM coding agents often:

- Design technical approaches around imagined future needs.
- Write specs and plans that hide unclear data ownership or compatibility risk.
- Add branches instead of fixing bad data structures.
- Over-engineer solutions for imaginary future needs.
- Write tests for implementation details instead of real behavior.
- Refactor unrelated code while missing compatibility risks.
- Prefer theoretical cleanliness over existing users.
- Review syntax while ignoring the design smell underneath.

## The Solution

One reusable skill that applies Linus-style engineering taste across the whole development lifecycle:

| Principle | Addresses |
| --- | --- |
| **Good Taste** | Special cases, awkward data structures, branch-heavy code |
| **Never Break Userspace** | Behavioral regressions and incompatible "cleanups" |
| **Pragmatism** | Imaginary threats and academic architecture |
| **Simplicity Obsession** | Deep nesting, bloated APIs, needless abstractions |

## When to Use

Use this skill when asking an agent to:

- Design a technical approach.
- Write a spec or development plan.
- Practice test-driven development.
- Write production code.
- Refactor or optimize code.
- Review code and assess implementation taste.
- Improve maintainability, robustness, simplicity, or backward compatibility.

## The Four Principles

### 1. Good Taste

Eliminate edge cases by improving data structures. Good code makes the common operation obvious and unconditional.

### 2. Never Break Userspace

Existing behavior is a contract. A change that breaks users is a bug, no matter how theoretically correct it looks.

### 3. Pragmatism

Solve real problems. Reject complexity justified only by future flexibility, elegance, or abstract purity.

### 4. Simplicity Obsession

Keep functions short, ownership clear, and nesting shallow. Complexity is the root of most bugs.

## Output Modes

The skill can shape different engineering outputs:

- **Spec Judgment** - Check whether a spec names real data, behavior, non-goals, and compatibility risks.
- **Plan Judgment** - Check whether a plan orders work around data structure, behavior, tests, and migration.
- **Implementation Guidance** - Define the data structure, invariant, straight-line code path, tests, and compatibility contract.
- **Refactoring Guidance** - Decide whether a refactor actually removes complexity without changing behavior.
- **TDD Guidance** - Keep tests focused on real behavior and compatibility, not implementation details.
- **Code Review Output** - Score taste, call out fatal issues, and propose the smallest maintainable fix.

## Install

**Option A: Claude Code Plugin (recommended)**

From within Claude Code, add this repository as a plugin marketplace:

```text
/plugin marketplace add bingshuoguo/linus-torvalds-skills
```

Then install the plugin:

```text
/plugin install linus-torvalds-skills@linus-torvalds-skills
```

Reload plugins so the skill becomes active:

```text
/reload-plugins
```

The marketplace metadata lives in:

```text
.claude-plugin/marketplace.json
```

The skill entrypoint is:

```text
skills/linus-guidelines/SKILL.md
```

**Option B: Per-project instructions**

Copy or merge [`linus-guidelines.md`](./linus-guidelines.md) into the target project's instruction file.

**Private repository note:** This repository is private by default. Claude Code can install it only in environments that have GitHub access to `bingshuoguo/linus-torvalds-skills`. Make the repository public if you want anyone to install it directly.

## Using with Cursor

This repository includes a Cursor project rule at [`.cursor/rules/linus-guidelines.mdc`](./.cursor/rules/linus-guidelines.mdc). Open the folder in Cursor and the rule applies automatically with `alwaysApply: true`.

See [CURSOR.md](./CURSOR.md) for details.

## How to Know It Is Working

These guidelines are working if agents:

- Start specs, plans, implementation, and reviews from data structure and compatibility risk.
- Reject speculative abstractions.
- Prefer deleting special cases over adding conditionals.
- Write tests for real behavior and regression risk.
- Refactor only when it reduces complexity or fixes the data model.
- Call out breakage risks before proposing cleanups.
- Produce small, practical fixes instead of broad rewrites.

## License

MIT
