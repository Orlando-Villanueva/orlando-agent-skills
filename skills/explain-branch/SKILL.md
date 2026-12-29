---
name: explain-branch
description: Explain how a GitHub pull request (including one already in the conversation), local Git branch, or current working-tree implementation works, from user-visible behavior through its important code paths and tests. Use for teaching-oriented branch walkthroughs and implementation handoffs; do not use for defect-first reviews, code-quality audits, or requests to fix the branch.
---

# Explain Branch

Give an experienced developer a compact explanation of what changed, why it matters, and how the code makes it work. Inspect the full diff even when the answer is short.

## Invocation

Remain read-only. Do not change Git state, fetch Git objects, switch branches, edit files, or publish anything.

Accept one optional target, either as an argument or in the user's request:

```text
$explain-branch
$explain-branch https://github.com/owner/repo/pull/123
$explain-branch owner/repo#123
$explain-branch #123
$explain-branch feature/example
```

## Choose the target

1. Honor an explicit target first. An explicit request for the current branch or working tree selects local mode even during a PR discussion. Treat a bare number as a PR number unless it also names a local branch, in which case ask which one the user means. Resolve an unqualified PR number from the conversation's clear repository or the local GitHub origin. Ask if the repository is ambiguous.
2. With no target, use the single PR clearly under discussion, including an attached PR or the PR just reviewed. Ignore incidental links and superseded topics. If multiple PRs are plausible, ask which one to explain.
3. Otherwise use the current local branch. No PR lookup is needed for local mode.

## GitHub pull request

A PR works without a local clone or branch, including from a clean default branch or detached HEAD. Never silently substitute the checkout when PR access fails.

1. Prefer the GitHub connector. Use read-only GitHub CLI operations such as `gh pr view`, `gh pr diff`, and `gh api` for gaps. Resolve the canonical PR URL, description, base branch and SHA, head repository and SHA, and changed-file count. Refresh these even after an earlier review.
2. Inspect the full PR diff from the merge base to the head. Check file counts, pagination and truncated or missing patches. Read surrounding source and repository instructions at the head SHA, using the head repository for forks. Use the merge base for removed code and before/after comparisons. If the exact commits already exist locally, `git diff <base-sha>...<head-sha>` and `git show <head-sha>:<path>` are equivalent read-only options. Exclude local edits.
3. Recheck the revisions after reading live PR data. If they changed, refresh affected evidence before explaining. If source is unavailable, identify the gap and request the missing access or diff when needed. Label partial coverage explicitly.
4. Link the PR, identify the explained head SHA and base branch, and use GitHub permalinks to the inspected revision and lines. Distinguish CI results for that revision from author-reported checks and your own observations.

## Local branch or working tree

1. Confirm the current directory is a Git worktree. If not, ask the user to run the skill in a repository.
2. Detect the default branch from the local `refs/remotes/origin/HEAD` symbolic ref. If unavailable, fall back to a local `main` branch, then a local `master` branch. If none can be resolved, explain that the comparison base could not be determined and stop.
3. If an argument was supplied, verify that `refs/heads/<argument>` exists. Do not accept a remote-tracking branch, tag, raw commit, or similarly named revision. If it does not exist, ask for an existing local branch name.
4. If no argument was supplied, resolve the current symbolic branch:
   - When it is not the detected default branch, select it.
   - When it is the default branch, select its working tree only if staged, unstaged, or untracked changes exist.
   - For detached HEAD, or a clean default branch, ask the user to provide or switch to a local branch with changes.
5. Compute the merge base between the selected local branch and the detected default ref. Use the merge-base-to-selected-branch diff as the committed change that would merge.
6. Include staged, unstaged, and untracked changes only when the selected branch is currently checked out. Keep them visibly separate from committed branch changes. Inspect untracked files directly because ordinary Git diffs omit them.
7. If neither committed differences nor applicable working-tree changes exist, stop successfully and ask the user to provide or switch to a local branch with changes.

Use safe Git inspection commands such as `git symbolic-ref`, `git show-ref --verify`, `git merge-base`, `git diff`, `git status --short`, `git ls-files --others --exclude-standard`, and `git show`. Quote branch and path arguments safely, and use `--` before paths.

## Understand the implementation

Read applicable repository instructions, including a neighboring ignored `AGENTS.local.md` when present. Inspect the complete selected diff, then read enough surrounding code, call sites, tests, configuration, schemas, and types to understand the changed behavior. Follow important execution paths beyond changed lines when necessary.

Identify the branch's central behavior and organize the explanation around how it runs, not around an exhaustive file list. Adapt the depth and vocabulary to the implementation: frontend, backend, infrastructure, documentation, and refactoring branches need different structures.

Do not hunt for defects, assign severities, give a quality verdict, or recommend unsolicited fixes. If behavior is surprising, explain factually what the code does and where that behavior comes from.

## Write a compact walkthrough

Scale the answer to the number of distinct behavior changes. A small fix in a complex system is still a small fix. Aim for 80–150 words for one focused change, 150–300 for a typical branch, and up to 450 for several interacting changes. These are ceilings to aim under, not quotas. Expand when the user asks for a deep dive, and keep follow-ups focused on the requested part.

- Open with the practical effect and the problem it solves. Put the PR link, short head SHA and base branch together on one line when applicable.
- Trace the changed path once in execution order. Explain the key decision or mechanism and why it works. Group repeated edits that serve the same purpose. Include existing architecture only where it explains the change, a consequential edge case, or an important guarantee.
- Link the most useful source lines inline. Use revision permalinks for PRs, exact local paths for the checkout, or revision and path for another local branch. Inspect every file but omit routine wiring, unchanged internals and file inventories from the answer. Clearly distinguish applicable uncommitted work.
- Close with a sentence on what the relevant tests demonstrate and any material verification gap. Distinguish coverage from observed results, author reports and CI. Never imply a check ran without evidence.

Use short paragraphs or a few bullets. Skip numbered sections for small changes. Prefer inline code. For complex flows, use one small example, snippet or rendered diagram only when it replaces a longer explanation. Avoid repeating the same point in a diagram, prose and a closing recap. Omit generic tutorials, unrelated review findings, and lists of unaffected areas.

Before sending, check that the reader can explain the effect, the mechanism and the evidence. Cut anything that adds no new understanding.
