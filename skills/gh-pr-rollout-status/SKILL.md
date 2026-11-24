---
name: gh-pr-rollout-status
description: Share DEV deployment and testing progress, and production rollout progress when relevant, with people following the user's own GitHub PRs.
---

# GitHub PR rollout status

Resolve the PRs, their current bodies and draft states, any linked companion PR,
and the actual rollout evidence. Use GitHub, saved preview evidence, deployment
runs, or confirmed ticket state as applicable. Distinguish a queued request, a
successful deployment, and completed testing. For CI-backed claims, match the
checks to the candidate head. Use a release SHA or runtime release label only
when verified. A saved preview proves preview readiness.

## Description format

Default to one GitHub alert at the top of the PR body. Give people following
the PR a short, bold current state and one sentence explaining what is
happening or what needs to happen next. Link to the most relevant evidence
when available. Include a request to readers only when they have an action
to take. Replace the existing rollout status on each update.

Use **Ready for testing** only when people can start testing now and the
required gates are verified. For example, when testing requires a healthy
deployment and a preview pinned to the verified runtime release, confirm both
before using the label. While a gate is outstanding, describe the current
state and the condition for testing to start.

```markdown
> [!IMPORTANT]
> **DEV deployment in progress.** Joint testing starts after the deployment is healthy and the preview is pinned to that release. [Deployment run](https://github.com/OWNER/REPO/actions/runs/RUN).
```

For paired application and dashboard PRs, keep the DEV status consistent
across both. The application PR gets the short DEV status and a link to the
shared checklist on the dashboard PR. Use a separate production alert when
production has a distinct action or decision readers need to see. Leave a blank
line between alerts. Keep the application PR focused on DEV when production
follows the normal merge and release process.

Use `## DEV rollout checklist` for observable milestones such as preview
readback, deployment, release and test-window alignment, and joint telemetry
validation. Use `## Production rollout checklist` for applicable later work
such as canonical GitOps delivery, sync and health, dashboard readback, and
production signal verification. Adapt the text to the actual workflow. Check
off a step only when evidence supports it. Keep rollout steps and status labels
distinct from GitHub draft or review state.

Keep short checklists visible. When a checklist or its supporting evidence
becomes lengthy, put them in a collapsed `<details>` section and use the
checklist title as its `<summary>`. Keep the status alert visible at the top,
outside the collapsed section. Leave a blank line before and after the Markdown
inside the section.

```markdown
<details>
<summary>DEV rollout checklist</summary>

- [x] Verify DEV deployment health
- [x] Confirm the preview is pinned to the deployed release
- [ ] Complete joint telemetry validation

</details>
```

## Apply and verify

Preserve the rest of the PR description, template structure, and links. Prefer
the GitHub connector for reading and editing. If body editing is unavailable,
write the exact Markdown to a temporary file and use `gh pr edit --body-file`.
Read back each description and verify that the alert is above any collapsed
section, the checklist state is correct, and the draft status is preserved. An edit to the description does not authorize
deployment, merge, Jira transitions, review-state changes, or comments.
