# Ops Issue Follow-up

An agent skill for following up on project or system maintenance issues without going deep before the issue, ownership, and investigation direction are clear.

Use it when Codex is asked to follow up, analyze, investigate, or respond to an @mention for an operational issue. The skill keeps the workflow grounded in confirmed facts, project ownership, local context, verified evidence, and concise incident-style summaries.

## When To Use

- Project or system maintenance issues.
- Operational data issues where the path should be traced from data record to producer, dependency, persistence, and reporting.
- Investigation requests that need ownership, impact, time range, examples, and likely branches clarified before implementation or remediation.

## When Not To Use

- General feature implementation without an operational issue.
- Broad architecture redesign.
- Code review, security audit, or threat modeling without an incident or maintenance follow-up context.

## Installation

Clone this repository into your agent's skills directory. For Codex, use:

```bash
git clone https://github.com/xiluoduyu/ops-issue-followup.git ~/.codex/skills/ops-issue-followup
```

Then invoke it by name:

```text
Use $ops-issue-followup to investigate this operations issue and summarize the confirmed evidence.
```

## License

MIT
