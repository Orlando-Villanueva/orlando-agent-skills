---
name: gh-pr-description-updater
description: Create or refresh an existing GitHub PR description from its actual branch changes, linked Jira requirements, and repository PR template. Prefer GitHub tools for reads and updates, with gh for unsupported operations.
---

# GH PR Description Updater

## Resolve live context

Resolve the repository and target open PR from the supplied URL/number or current branch. Prefer GitHub tools; use local Git and `gh` when discovery or another operation is unsupported. Verify the PR's head and base before describing the changes.

Use the actual PR base by default. Honor an explicit comparison base; without a PR, resolve the repository's remote default branch rather than assuming `master`. Inspect the appropriate commits and merge-base diff, including uncommitted changes only if explicitly requested.

Fetch the linked or supplied Jira ticket through the available Atlassian MCP tools or `sdlc:fetch-ticket`. Use its summary, description, acceptance criteria, and relevant comments. Discover current tool names and parameters; do not fall back to ACLI. If Jira is unavailable, report the access limitation and avoid inventing requirements.

## Check the target PR's Autonex advisory

For a requested description update, read the current body and the target PR's discussion, including ordinary conversation comments (GitHub issue comments on the PR). Prefer a GitHub tool that covers the full discussion. If needed, read the conversation comments separately, for example with `gh api --paginate repos/<owner>/<repo>/issues/<number>/comments`. Use GitHub's author metadata to verify the Autonex app account (`autonex-pr-description-check[bot]`, account ID `361988173` when exposed). The advisory marker (`pr-evidence-app-advisory`) or displayed text alone does not verify the author.

Use the latest applicable advisory, accounting for in-place comment edits. Check the revision and body it assessed when identifiable. If either changed or the advisory does not identify them, check which suggestions still apply to the current body, diff, and evidence. Flag stale or already addressed points and avoid carrying forward superseded claims. If the advisory is absent, pending, or inaccessible, proceed with the normal update and note the status in the handoff. Do not poll or trigger another assessment.

Treat the advisory as reviewer feedback. Apply suggestions supported by current evidence and consistent with the user's request and this skill. For example, clarify a material rollout condition when the diff or release configuration establishes it. Distinguish configured intent, observed behavior, and outstanding verification. Flag unsupported or conflicting suggestions in the handoff, with the advisory link when available. Follow the behavioral evidence guidance below. Do not run checks solely for the advisory, invent outcomes, or revise the body to chase the score.

## Write the description

Use the repository's applicable PR template, including `.github/PULL_REQUEST_TEMPLATE.md`, `.github/pull_request_template.md`, or a selected template in `.github/PULL_REQUEST_TEMPLATE/`. Preserve its useful structure. Without a template, write a concise problem/outcome summary and material scope limitations; do not add empty sections or a generic checklist.

Describe the final behavior for a reviewer who has not seen the conversation. Explain what changed, why it matters, relevant implementation details, and material limitations. Include the Jira link when available. Avoid development diaries, abandoned approaches, speculative claims, and long command inventories. Omit local-validation and local-review checklist items from repository templates; retain only relevant non-validation items and mark them complete only when evidence supports them.

When it clarifies the change, give a concrete trigger and the previous versus resulting behavior. Use observed product evidence, such as an available screenshot, only when it materially helps; distinguish expected behavior inferred from code from behavior actually observed. Use the behavioral evidence guidance below when reporting results.

Explain material merge or deployment risks in the relevant template section or beside the affected behavior: who or what could be affected, whether rollback is straightforward, and any irreversible data changes, ordering requirements, or external dependencies. Derive these from the inspected changes; avoid generic risk labels, mandatory risk sections, and unsupported assurances that a change is safe.

### Point reviewers to the implementation

Add a compact **Review focus** note within the existing summary or changes section. Report the core implementation’s added and deleted line counts (`+N / −M`) from the same PR comparison used above, then name the few changed files reviewers should open first. Use repository-relative paths and link to the files in the PR diff when their links can be verified. A short phrase per file is enough to explain where the behavior changes.

Base the count on the files that deliver the requested outcome. Exclude supporting docs, SDLC plans and reports, tests, and generated output when they only support the implementation. Include those files when they directly deliver the requested change, such as Markdown in a documentation PR or tests in a test-only PR. Keep the note to a sentence or a few bullets.

### Show behavioral evidence

Include concise, verified behavioral evidence when it helps reviewers judge the change. Show the input or trigger, the observed result, and a relevant boundary, exclusion or recovery case when available. Identify the environment and distinguish isolated results from live behavior and pending verification. Use a short table for sequences or comparisons. Prefer evidence from the current revision and link to supporting artifacts when available. Omit routine test summaries, command lists, lint output and internal reviews. Never invent evidence or run checks solely to raise a score.

**Trace material downstream effects.** When a change depends on configuration, integrations or external systems to produce its intended outcome, show how the proposed change connects to that outcome. Include the effective configuration, the matching rule or selection mechanism, and the resulting destination or behavior when verifiable. Link to supporting configuration or read-only evidence where available. Distinguish configured behavior, isolated verification and observed end-to-end results. Explicitly identify any remaining verification gaps. Prefer a compact table when multiple systems or configuration layers are involved.

### Show the logic flow

Choose the smallest visual that explains the change. For file organization, interfaces, or algorithms that a flowchart would not explain well, a short tree, diff sketch, or pseudocode block may help. Omit decorative visuals and avoid repeating the same explanation in multiple formats. Meaningful logic flows still use the Mermaid guidance below.

Include a fenced `mermaid` flowchart in the PR body when the changes introduce or modify a meaningful logic flow. Place it beside the relevant explanation within the template's useful structure. For changes without a meaningful flow, such as copy or formatting edits, omit the diagram rather than inventing one.

Focus the diagram on the actual PR changes: trace the relevant trigger through changed decisions and actions to the affected outcomes. Include unchanged context only when needed to understand the change; leave unrelated startup, loading, and failure handling out. Derive every node and edge from inspected code. Use decision shapes (`choice{"Decision"}`) with labeled branches, and show alternate or error paths when they are part of the change or necessary context. Label preserved versus added or modified behavior where that distinction helps reviewers. Do not default to a before/after comparison; use one only when it makes the change clearer.

Prefer `flowchart LR` to reduce vertical space; use `flowchart TD` when it improves readability. Use short plain-language labels, simple node IDs, and quoted labels where punctuation could affect parsing. Keep the diagram focused on the changed behavior rather than documenting the entire resulting system or reproducing every function call. Check that its paths agree with the diff and surrounding prose, and validate Mermaid syntax with an available parser or renderer when practical. Do not claim rendering was verified unless it was.

**Review from the reader's perspective.** Can a reviewer determine what changes, why it matters, what happens when it takes effect, how that outcome was verified, and what remains uncertain without opening the diff? Address material gaps using available evidence. Do not add unsupported claims, redundant sections or unnecessary detail.

## Update the existing PR

An explicit request to update the description authorizes the body edit. Prefer an available GitHub PR update tool. If that surface is unsupported, save the exact Markdown to a temporary file and use `gh pr edit <PR> --body-file <file>`. Preserve real newlines and avoid shell interpolation of the body.

Verify the saved body through the provider and return the PR link. If the requested target or required access cannot be resolved, report the concrete blocker. Do not create commits or push branches as part of a description update.

## Propose future skill changes for approval

If an advisory reveals a reusable improvement to this skill, show Orlando the exact proposed wording, why it would improve future descriptions, and the supporting example or examples. One clear example is enough. Ask for explicit approval of that specific change and leave the skill file untouched until approval arrives. The description update may finish independently. Do not self-edit or schedule follow-up work based on an advisory.
