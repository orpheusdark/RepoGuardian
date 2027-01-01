# RepoGuardian

A deterministic agent specification for repository audits and pull-request reviews.

| Project context | Technology |
| --- | --- |
| Personal developer-tool experiment | GitAgent · YAML · Markdown · Node.js tooling |

## What it does

Defines audit, PR-review, scoring and safe-patch planning skills with severity criteria and structured output. Includes a sample demonstration and validation commands.

## Scope and status

Agent specification and demo; not a verified autonomous security scanner.

## Skills

- Repository audits with severity and evidence.
- Pull-request review and verdicts.
- Structured scoring and prioritized remediation.
- Safe patch planning; critical logic requires review.

## Validate the agent

```bash
git clone https://github.com/orpheusdark/RepoGuardian.git
cd RepoGuardian
npx -y @open-gitagent/gitagent validate -d ./my-agent
npx -y @open-gitagent/gitagent export --format system-prompt -d ./my-agent
```

The optional GitClaw runner and an example output are documented in [my-agent/README.md](my-agent/README.md). Review proposed edits before applying them.

---

[Explore my project portfolio](https://orpheusdark.github.io/projects) · [GitHub profile](https://github.com/orpheusdark)
