# HIVE Swarm

Give Codex one goal. A lead assigns independent work, checks the evidence and returns one answer.

```text
$swarm Use two workers to review this repository. One checks error handling,
the other checks test coverage. Stay read-only. Rank findings by impact
and give a reproducible example for each confirmed issue.
```

## Install

Download the repository ZIP and extract it. Copy the [swarm](swarm) folder into the directory below for your system. Back up an existing swarm folder first.

| Platform | Personal skills directory |
| --- | --- |
| macOS and Linux | `~/.agents/skills/` |
| Windows | `%USERPROFILE%\.agents\skills\` |

Check that the resulting path ends in `skills/swarm/SKILL.md`. Start a new Codex session and select `$swarm`. If it is missing, restart Codex and check for a nested folder. Remove the copied folder to uninstall.

## Try it

```text
$swarm Use exactly two subagents. Have one sum the squares from 1 to 10
directly and the other use a formula. Report both results and the worker count.
If delegation is unavailable, stop and say so.
```

Expect two independent results of **385**. Check the session's agent activity to confirm both workers ran.

## How it works

The [instructions](swarm/SKILL.md) give each writable file one owner. The lead handles shared changes and verifies the combined result. The default is two workers, with a third for distinct work. Small tasks may use one checker. Specify a smaller budget or read-only scope in your prompt.

The [configuration](swarm/agents/openai.yaml) requires explicit invocation. Parallel work depends on native Codex subagent support and consumes usage. When delegation is unavailable, the lead discloses this and can work sequentially unless parallelism is required.

## Privacy

The skill consists of instructions and metadata. It includes no scripts, telemetry or credentials. It uses your Codex session and its permissions. Keep secrets out of prompts and use a restricted workspace for sensitive projects.
