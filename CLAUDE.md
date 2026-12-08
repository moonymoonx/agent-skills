# agent-skills

This is the agent-skills project — a collection of production-grade engineering skills for AI coding agents.

> **Scope:** This file configures agents working on the [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) repository itself, not other projects. Don't copy it into another project or a global agent configuration; the reusable assets are the skills in `skills/`.

## Project Structure

```
skills/       → Core skills (SKILL.md per directory)
agents/       → Reusable agent personas (code-reviewer, test-engineer, security-auditor, web-performance-auditor, accessibility-auditor)
hooks/        → Session lifecycle hooks
.claude/commands/ → Slash commands (/spec, /plan, /build, /test, /review, /code-simplify, /ship; plus the /webperf and /a11y specialist audits)
references/   → Supplementary checklists (testing, performance, security, accessibility, observability)
evals/        → Skill eval cases + framework (see evals/README.md)
docs/         → Setup guides for different tools
```

## Skills by Phase

**Define:** interview-me, idea-refine, spec-driven-development
**Plan:** planning-and-task-breakdown
**Build:** incremental-implementation, test-driven-development, context-engineering, source-driven-development, doubt-driven-development, frontend-ui-engineering, api-and-interface-design
**Verify:** browser-testing-with-devtools, debugging-and-error-recovery
**Review:** code-review-and-quality, code-simplification, security-and-hardening, performance-optimization, accessibility-engineering
**Ship:** git-workflow-and-versioning, ci-cd-and-automation, deprecation-and-migration, documentation-and-adrs, observability-and-instrumentation, shipping-and-launch

## Conventions

- Every skill lives in `skills/<name>/SKILL.md`
- YAML frontmatter with `name` and `description` fields
- Description starts with what the skill does (third person), followed by trigger conditions ("Use when...")
- Every skill has: Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification
- Shared references are in the root `references/` directory; the emerging convention for self-contained, distributable skills keeps a skill's own references inside `skills/<name>/references/`
- Supporting files only created when content exceeds 100 lines

## Contributing

Before adding a new skill or significantly reworking an existing one, run the pre-flight checks in [CONTRIBUTING.md](CONTRIBUTING.md#before-proposing-a-new-skill): search the catalog, check open PRs, confirm the idea fits [docs/skill-anatomy.md](docs/skill-anatomy.md), and justify the gap. Prefer extending an existing skill over adding a near-duplicate. CONTRIBUTING.md is the single source of truth for this workflow; do not restate its checklist here or elsewhere, link to it.

## Commands

- `npm test` — Not applicable (this is a documentation project)
- Validate: Check that all SKILL.md files have valid YAML frontmatter with name and description
- Evals: `node scripts/run-evals.js` — trigger/routing evals for every skill (CI); `--behavioral <skill>` for graded runs

## Pull Requests

PRs target the upstream repository's default branch. In a typical fork setup the upstream remote is `upstream` and your fork is `origin`, but the exact remote names are not what matters here.

- Before opening a PR, search the upstream repository's open PRs and issues for work that touches the same files or rules. If any overlaps, coordinate (build on it, align your rules with it, or rebase after it merges) instead of opening a conflicting PR.
- Prefer small, focused PRs over large refactors of widely shared files (for example, files under `scripts/`), which are more likely to collide with in-flight work.

## Boundaries

- Always: Run the CONTRIBUTING.md pre-flight checks before creating a new skill directory
- Always: Follow the skill-anatomy.md format for new skills
- Always: Check the upstream repo's open PRs and issues for overlap before opening a new PR
- Never: Add skills that are vague advice instead of actionable processes
- Never: Duplicate content between skills — reference other skills instead. The one exception: the copies in `skills/<name>/references/shared/` are generated from the root `references/` by `node scripts/sync-shared-references.js` and are never edited or deleted by hand

<!-- skill-packs:start -->
## Skill packs: pstack + Impeccable

This repo uses two skill packs. **The skills are not committed** (to keep the repo small). They are fetched at session start into `.agents/skills/` (git-ignored):
The list of packs lives in one central place: [moonymoonx/skill-registry](https://github.com/moonymoonx/skill-registry) (`skill-packs.txt`). Add a pack there once and every repo gets it on its next session. A repo can add or override packs with its own `skill-packs.local.txt`.

- **pstack** (engineering rigor, by Poteto, <https://github.com/cursor/plugins/tree/main/pstack>)
- **Impeccable** (frontend design, by Paul Bakaus, <https://impeccable.style>)

### How each agent gets them
| Agent | How |
|---|---|
| Claude Code (local) | `.claude/settings.json` registers the two plugin marketplaces, pinned to a commit. First time: trust the folder, then `claude plugin install pstack@cursor-plugins` and `claude plugin install impeccable@impeccable` (once per machine). |
| Gemini CLI, Antigravity (local) | Claude's SessionStart hook does not run for them. Run `bash scripts/fetch-skill-packs.sh` once per clone (about 20 s), or ask the agent to run it. It fills `.agents/skills/`. |
| Antigravity cloud (remote agents) | `.agents/environment.json` runs `bash scripts/fetch-skill-packs.sh` in each new remote conversation. |
| Jules | Paste `bash scripts/fetch-skill-packs.sh` into the repo's environment setup (Configuration > Initial Setup) and click Run and Snapshot. Jules itself only documents reading `AGENTS.md`, so treat skill use by Jules as unverified. |
| Manual | `bash scripts/fetch-skill-packs.sh` |

If `.agents/skills/` is empty, run the fetch script before relying on a skill.

### When to use which
pstack:
- `sharpen`: a prompt or task is vague. Make it deeper, not bigger, before starting.
- `architect`: sketch types and module shape before writing non-trivial code.
- `tdd`: only when asked for a failing or regression test, or the bug has a cheap local test target.
- `blast-radius`: before shipping a change, find what it could break elsewhere and prove it with real code.
- `interrogate`: adversarial multi-model review of a change or design.
- `arena`: several competing attempts at one hard artifact, then merge the best parts.
- `swarm`: fan out parallel workers, get one report.
- `correct`: turn mistakes agents keep repeating here into lints, types or tests.
- `no-comments`: strip low-value code comments.
- `show-me-your-work`: keep a decision log (TSV) for long or unattended runs.
- `create-verification-skill`: generate a skill that drives this app like a user to prove a change works.
- `unslop`: cut AI tells from prose.
- `poteto-mode` and `principle-*`: the house style and the engineering principles behind the rest.

Impeccable (run `/impeccable init` once per project to write PRODUCT.md and DESIGN.md):
- `/impeccable craft` or `shape`: build or plan a new UI.
- `/impeccable critique` then `audit`: review an existing UI (design quality, then accessibility and performance).
- `/impeccable polish`, `typeset`, `colorize`, `animate`, `bolder`, `quieter`, `distill`, `harden`, `clarify`, `adapt`, `optimize`: targeted improvements.
- Skip it for backend-only work.
<!-- skill-packs:end -->
