# Agent Notes

<!-- agent-rules:begin | управляется sync-agent-rules.py, правьте dev-utils/agent-rules/ -->

## Workspace map

For cross-project or unclear scope, reuse the task's route or call
`cujoko-dev` (`route_task`, then `get_system` or `get_repo` as needed).
Fall back to `.ai/projects.md` and the system page at `C:\Dev` or `/workspaces`.
Maintain the map in `.ai/`. Shared tools live in `Others/dev-utils`.

For 1C metadata, check the version and date of the XML dump listed in
`.ai/workspace.md` under “1C configuration dumps”.

## External project notes (`.notes/`)

This optional junction holds local context. Start at `.notes/_current.md`
when needed. Prefer `status: active` or `reference` and the task notes in
`10-urgent/` or `20-active/`; treat archived tasks and drafts as history.
Verify notes against code, configuration and tests before relying on them.

## Reading files and skills

Before project commands or edits, read the checkout's `AGENTS.md`.
In further checkouts read the local portion and new shared sections
(`cujoko-dev get_agents_md` supports both). Use the target checkout's
`.agents/skills/<name>/SKILL.md` for the relevant workflow, even when
another repository has a skill with the same name.

Reuse unchanged context. Search large files by symbol, summarize logs
and open only the references needed for the current decision.

## Shared agent board

Before edits, shared-resource runs or handoffs, run
`python C:\Dev\Others\dev-utils\board.py read --repo <domain/project>`
(adapt the workspace root on other hosts). Verify relevant posts.
For handoffs use `agent-board` or `board.py post -h`.

**Machine-wide 1C lock.** Use `scripts/run.ps1` in `Python/ctl-1c`,
`Python/codemask-1c-core`, `Python/parse-1c-build` or `Python/protect-1c`.
From another checkout pass `-WorkingDirectory`. Set `-Lock 1c` when detection
may miss a 1C call. Reserve `-Lock none` for work outside 1C. Lock setup
exit 2 means nothing started. For exit 75 wait with `-LockWaitSec`.

## Working style

- Keep read-only tasks read-only and preserve others' changes. Resolve
  reversible blockers within scope. If a step is blocked, finish independent
  work. Ask before substituting a different result or when uncertainty
  affects architecture, security, compatibility, public contracts or
  irreversible actions.
- Scale checks to risk and the affected callers and consumers. Cover gaps
  in existing tests and keep required checks. Verify that the intended cases
  ran and fix in-scope failures. Finish when the requested outcome and
  applicable checks are satisfied.
- Flag significant blockers or scope changes early. Report results with
  evidence. Distinguish observations from assumptions. Explain material
  decisions, failures, skips and remaining risks. In readiness reviews,
  trace service boundaries and give a verdict.
- Apply shared changes to the affected checkouts. Maintain shared rules in
  `Others/dev-utils/agent-rules`. Expose user-facing validation commands
  through the project CLI or menu.
- For BSL edits, follow `Others/dev-utils/skills/bsl-evotor-formatting/SKILL.md`
  and preserve encoding and line endings.

## Invariants and decisions

Preserve established contracts. Check local invariants against requirements,
code and tests. Prefer enforcing them in code, schemas or focused tests.
Ask before relaxing a contract unless the request authorizes it.

For architectural or contract changes, consult relevant `docs/decisions/`
records. Document accepted significant decisions in the project's format.
Supersede an older decision with a new record when it changes.

## Commit messages

Check the target branch before branching, committing or opening a PR.
Commit only on explicit request. For changed repositories, suggest one
concise, imperative commit message in the style of recent commits. Without
an established style, use `scope: description` with the affected component
as scope. Split unrelated changes when preparing commits.

<!-- agent-rules:end -->
