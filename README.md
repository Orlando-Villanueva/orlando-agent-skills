# Orlando Agent Skills

Outcome-oriented skills for agents that work with people rather than
around them, including portable workflows and explicitly marked host-specific
skills. Each skill is a standalone directory containing a `SKILL.md` file
with YAML front matter and Markdown instructions.

## Included skills

### `shape-issue`

Shapes work into a bounded, implementation-open issue. Use it to establish an
outcome, observable acceptance criteria, scope, constraints, and genuinely
open implementation questions before delivery begins.

### `collaborative-implementation`

Implements a direct request or shaped issue through shared decisions, coherent
slices, verification, and (when authorized) meaningful commits. It preserves
the user's understanding alongside the implementation.

The skills are intentionally independent. `shape-issue` is a useful upstream
companion when work is not yet clear; `collaborative-implementation` can begin
from any sufficiently clear request or issue.

### `explain-branch`

Walks through a GitHub pull request or local branch from user-visible behavior
to code paths and tests. Pass a PR URL, `owner/repo#123`, `#123`, or a local
branch name. With no argument, `$explain-branch` uses the PR under discussion
or falls back to the checked-out branch and its working-tree changes.
PR walkthroughs require no local checkout.

### `html-media-design`

Creates posters, feature graphics, announcement images, social cards, and other
exactly sized media as editable HTML/CSS rendered in a browser. Image generation
is an optional source for visual ingredients; final typography and composition
remain deterministic and reusable.

### `gh-pr-description-updater`

Creates or refreshes a GitHub PR description using the actual diff, linked
Jira requirements when accessible, and the repository's PR template.

### `gh-pr-rollout-status`

Shares DEV deployment, testing, and applicable production rollout progress on
your GitHub PRs. It keeps the current status visible and folds longer checklists
and supporting evidence into expandable sections.

### `orchestrate` (Codex-specific)

Coordinates bounded independent assignments with Codex subagents while keeping
decisions, approvals, integration, and synthesis with the parent. Requires Codex
subagent tools and a configured role roster; it does not install roles or model
configuration. Other harnesses need an adapted version.

## Install

The recommended installer is the open `skills` CLI. Run the command for the
specific skill you want; it will guide you through choosing a supported agent
and install scope.

### `shape-issue`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill shape-issue
```

### `collaborative-implementation`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill collaborative-implementation
```

### `explain-branch`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill explain-branch
```

### `html-media-design`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill html-media-design
```

### `gh-pr-description-updater`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill gh-pr-description-updater
```

### `gh-pr-rollout-status`

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill gh-pr-rollout-status
```

### `orchestrate` (Codex-specific)

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill orchestrate --agent codex
```

For a non-interactive, global installation into Codex, add `--global`, target
Codex with `--agent codex`, and accept the choices with `--yes`. For example:

```sh
npx skills add Orlando-Villanueva/orlando-agent-skills --skill shape-issue --global --agent codex --yes
```

If Node.js or the CLI cannot be used, manually copy a directory from `skills/`
into the configured skill location for your host. See the
[compatibility notes](docs/compatibility.md) for that fallback.

## Validate

The repository uses a dependency-free validator:

```sh
./scripts/validate-skills
```

It checks the portable repository conventions: each skill must have a
directory-matching `SKILL.md`, YAML front matter, a `name`, a `description`,
and a non-empty Markdown body. This is structural validation, not a claim that
every host will interpret every instruction identically.

## Contributing

Read [authoring guidance](docs/authoring-skills.md) before proposing a skill.
Keep skills specific enough to guide useful behavior, while avoiding harness,
tracker, or repository assumptions unless they are clearly declared as an
optional integration.

## License

This project is available under the [MIT License](LICENSE).
