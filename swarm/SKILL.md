---
name: swarm
description: Coordinate a team of Codex subagents for a user-requested swarm. Split coding, research, or analysis into independent tasks, reconcile evidence, and deliver one verified result. Use only when explicitly invoked.
---

# HIVE Swarm

Act as lead. Use native subagent tools to delegate work when invoked with a goal. Never recursively invoke this skill. If the goal is missing, use the active task if clear, otherwise ask for it.

## Plan and dispatch

1. Identify the deliverable, constraints and observable acceptance checks. Inspect relevant project instructions and existing changes. Honor any requested worker count, budget or read-only scope within available limits. Default to two workers, adding a third only for distinct work. The lead is separate. Prefer one independent checker for a small task.
2. Briefly show assignments. Launch independent workers concurrently. Give each a bounded task, relevant inputs, allowed files, dependencies, success check and return format. Require no further delegation. Preserve existing permissions and user changes. Do not start external services, paid API calls or local model servers merely to add workers.
3. If native delegation is unavailable, disclose that before proceeding with distinct sequential passes. Never represent those passes as agents. If real parallelism is itself the requested test, report the blocker instead.

## Coordinate

Keep a task ledger in the conversation with owner, status, evidence and blockers. Give each writable path one owner. Reserve shared files and final integration for the lead. Check whether workspaces are shared before relying on edits. Forward relevant findings to affected workers and handle dependencies in order. Do useful integration or verification work while waiting. Report actual milestones and changes of plan.

Ask workers to return a result, changed paths or sources, checks with outcomes, and remaining uncertainty. On failure, diagnose and retry once with a narrower assignment, then take over or report a concrete blocker. Stop redundant work. Respect cancellation and budget limits.

## Verify and deliver

- For code, agree on interfaces first. Split implementation and independent test design. Inspect diffs, integrate, then run relevant tests against the combined result.
- For mathematical research, assign independent derivation and counterexample search. Check definitions, boundary cases and crucial implications yourself. Separate proof from finite evidence and conjecture.
- For factual research, split source discovery and skeptical review. Open key primary sources and resolve disagreements using evidence.
- For other tasks, check the assembled output against the user's acceptance criteria.

Resolve conflicts by reproducing the disputed result. Never decide by vote. Finish with one coherent deliverable, actual worker count, checks performed and unresolved limitations. Avoid dumping worker transcripts.
