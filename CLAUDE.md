# CLAUDE.md — claude-agent-guide

## Repository Purpose

`info-mnml/claude-agent-guide` is a static HTML guide for building autonomous Claude Code agents.
It documents a three-level autonomy roadmap (headless mode → multi-agent → workflow integration)
with practical patterns, code samples, and reference links. The output is a single `index.html`
page served via GitHub Pages.

**Scope:** Documentation only. No backend, no build pipeline, no dependencies.

---

## MNML Organization

**Managing tier:** chief (CEO direct — org-wide infrastructure & tooling)

This repository is a shared resource for all MNML M-tiers
(chief / ba / consulting / thebotch / shift / web / events / sns).
Content updates that affect org-wide Claude Code practices require chief approval.

---

## claude-code-action Rules

### Trigger
- Issues containing `@claude` in the body automatically trigger claude-code-action.
- The action creates a branch `claude/issue-<num>-<YYYYMMDD>-<HHMM>` and opens a PR.

### Auto-merge
- Add the `auto-merge` label to an issue **before** filing it to enable automatic squash-merge after the PR is created.
- Without the label, the PR waits for M-tier review.

### PR titles & commit messages
- **English only.** Issue bodies may be in Japanese, but PR titles and git commit messages must be in English.
- Format: `<type>: <short description>` (e.g. `docs: add Level 3 MCP section`).

### Tests & lint
- There is currently no automated test suite or linter for this repo.
- If tests or a linter are added in the future, they **must pass** before merging.

---

## Issue / PR Template

Issues should follow this structure:

```
## 経緯
(Background / motivation)

## 要件
(Requirements — numbered list)

## 受け入れ条件
- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2
```

PRs auto-created by claude-code-action include `Closes #<N>` in the body.
Manually created PRs should reference the originating issue in the same way.

---

## Coding Conventions

This repository is **vanilla HTML / CSS / JavaScript** — no framework, no bundler.

### HTML
- Single-file output: all styles and scripts inline in `index.html`.
- Use semantic HTML5 elements (`<header>`, `<section>`, `<nav>`, `<footer>`).
- Keep `lang="ja"` on `<html>` (primary audience is Japanese).
- Validate markup before merging (W3C validator or equivalent).

### CSS
- CSS custom properties (`--variable`) for all colors and radii — no hard-coded hex values outside `:root`.
- Mobile-first media queries; breakpoint at `640px`.
- No external CSS frameworks.

### JavaScript
- Vanilla ES2020+; no external libraries.
- Keep scripts at the bottom of `<body>` or use `defer`.
- No `eval`, no `innerHTML` with untrusted content.

### General
- No minification required in source — keep human-readable.
- UTF-8 encoding, Unix line endings (`\n`).

---

## Secrets & Sensitive Files

**Never commit:**
- `.env` / `.env.*`
- `credentials.json` / `*credentials*`
- `.tokens*.json`
- Any file containing API keys, OAuth tokens, or passwords

If a secret is accidentally committed, rotate it immediately and contact the chief M-tier.

---

## Branch & Merge Rules

| Rule | Detail |
|------|--------|
| Default branch | `master` |
| Direct push to `master` | **Prohibited** — all changes via PR |
| claude-code-action branch pattern | `claude/issue-<num>-<YYYYMMDD>-<HHMM>` |
| Merge strategy | Squash merge (keeps history clean) |
| Branch deletion | Auto-delete after merge |

Human-authored feature branches: `feat/<short-description>` or `fix/<short-description>`.
