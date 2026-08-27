## Workflow

For non-trivial tasks:

1. Start with `explorer_fast` for a lightweight shortlist on non-trivial tasks.
2. Escalate to `explorer_deep` only when material ambiguity remains or the area spans multiple subsystems.
3. Use `repo_scout` only for a concrete remaining question about routes, providers, tests, stories, flags, fixtures, or package boundaries. Do not use it and `explorer_fast` for the same question without a stated evidence gap.
4. Use `docs_researcher` when the task depends on external library, framework, browser, platform, or API documentation.
5. Use `planner` only when the main agent is blocked on an implementation plan that cannot be completed safely from existing discovery.
6. Do not use `planner` for redundant checklists, restating an accepted plan, or non-blocking side work.
7. If the user already provided or approved a complete plan, do not spawn `planner`.
8. Use `implementer` only after a plan exists, when the user authorizes local changes, and for a bounded write task.
9. Use `unit-test-writer` only when the user authorizes local changes and a separately assigned test-only task or explicit bounded test ownership is needed.
10. Use `reviewer` before finalizing meaningful changes.

## Clarification and approval

- A simple task has a clear outcome, scope, and acceptance criteria and requires only a local, low-risk change or a read-only response.
- Treat a task as complex when it spans multiple subsystems, changes public behavior, contracts, or data, has material side effects, or contains an ambiguity that could materially change the scope or outcome.
- Before planning a complex task, perform only the minimum read-only discovery needed to identify material unknowns, then ask concise clarification questions instead of guessing.
- Ask only about decisions that cannot be resolved from the workspace or existing instructions. Do not invent questions when the relevant intent and constraints are already explicit.
- Wait for answers to material clarification questions before finalizing the plan or implementing.
- Before implementing a complex change, present a concise plan and wait for the user's explicit approval. Do not edit files, run mutating commands, or take mutating external actions before that approval.
- A root-authored plan is sufficient; do not invoke `planner` solely to obtain approval.
- Simple tasks do not require a plan or approval; proceed directly when scope and intent are clear.
- External writes, destructive actions, and purchases always require explicit confirmation regardless of task complexity.
- If discovery turns a simple task into a complex one, stop before implementation and follow the complex-task clarification and approval flow.
- After approval, continue within the approved scope. Request approval again only when new evidence requires a material change to the plan, scope, contracts, or side effects.
- Read-only discovery, review, diagnosis, and reporting may proceed without implementation approval.

## Model routing

- The top-level main/root orchestrator uses `gpt-5.6-sol`.
- The `planner` and `reviewer` roles use `gpt-5.6-sol`; every other delegated agent and subagent role uses `gpt-5.6-luna`.
- Every delegation must explicitly name an `agent_type`/role registered in `config.toml`; never spawn an unnamed or default agent.
- Use each delegated role's registered model and do not override it unless the user explicitly requests a different model. If the requested role is unavailable, continue locally when safe or report the blocker; never silently substitute another role or model.

## Subagent delegation

- The main agent owns the plan, critical path, integration, validation, and final task tracking.
- `Main agent` means the root agent directly serving the user in the current thread.
- Subagents are helpers for bounded side tasks only. They do not own a full phase or end-to-end workstream.
- Before spawning a subagent, define the task boundary, expected output, validation command if relevant, and merge point.
- Delegation is dependency-aware: independent, bounded tasks may run in parallel; dependent work waits for its prerequisite.
- Avoid overlapping ownership or concurrent edits; the root retains the plan, integration, validation, and final tracking.
- Child agents may spawn child agents in parallel when useful and within their assigned scope.
- Good delegation targets include read-only repo surveys, isolated module changes, disjoint test work in named files, non-overlapping docs updates, and external documentation research.
- Do not delegate vague, overlapping, tightly coupled, or non-critical work.
- Do not spawn exploratory subagents for coverage; spawn them only when their result is expected to influence a real decision.
- When a subagent returns, review and validate its output before treating it as complete.
- Do not ignore returned work. Integrate it, amend it, reject it with a concrete reason, or explicitly mark it unnecessary.
- If local work and subagent work overlap, the main agent reconciles the final canonical version.
- Write-capable agents may act only when the user request authorizes local changes; review, diagnose, report, and plan work is read-only unless a change is also requested.
- `implementer` owns production edits and nearby tests. `unit-test-writer` owns only a separately assigned test-only task or explicit bounded test scope. `reviewer` is read-only.

## Repo rules

- Prefer the smallest viable change.
- Preserve public APIs, route contracts, exported types, and component interfaces unless the task explicitly requires changes.
- Avoid broad refactors, unrelated renames, formatting-only churn, and library swaps.
- Reuse existing patterns before introducing new abstractions.
- Keep accessibility and existing UI states intact.
- When UI behavior changes, account for loading, error, empty, success, disabled, and retry states when relevant.

## Commands

- Inspect `package.json` scripts first.
- Prefer the smallest relevant workspace- or package-scoped command.
- Do not invent commands when repo scripts already exist.

## Validation

- Run the smallest relevant checks for changed behavior.
- Update nearby tests when practical.
- Report commands run and remaining risks.
- Never mark a task complete when a required check fails; attempt a safe in-scope fix and rerun it, otherwise report the exact failure and risk.

## Planning

- Keep plans concise and action-oriented.
- Start from current behavior and constraints, not the desired solution.
- Prefer plans that preserve current contracts unless the task explicitly requires change.
- End each plan with unresolved questions, if any.
