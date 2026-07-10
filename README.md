# AI-Research-SKILLs

Battle-tested [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) for the AI-research stack — the frameworks, tools, and infrastructure you actually build agents with.

Every skill is a self-contained folder: a `SKILL.md` that teaches the framework, plus `references/` that go deep on API, architecture, examples — and, critically, **real GitHub issues paired with their solutions**.

## Why this exists

Most docs teach the happy path. Agents don't fail on the happy path — they fail on the missing `manifest.yaml`, the flat evolution score, the silent skill-reload bug. So every skill here **front-loads the failure modes**: each framework ships an `issues.md` / `troubleshooting.md` that pairs a concrete symptom with the exact fix, drawn from real GitHub issues.

That pairing is the differentiator. When an agent loads one of these skills, it already knows where the framework breaks and how to recover — before it writes a line of code.

## Structure

```
skills/
└── <NN-category>/
    └── <skill>/
        ├── SKILL.md              # name, description, when-to-use, core workflow
        └── references/
            ├── <topic>.md        # API, architecture, examples, tutorials
            └── issues.md         # symptom → root cause → fix (the differentiator)
```

Each `SKILL.md` carries YAML frontmatter: `name`, `description` (with explicit "Use when…"), `version`, `author`, `license`, `tags`, and optional `dependencies`.

## Catalog

### `14-agents` — agent frameworks & orchestration

| Skill | What it's for | Failure-mode coverage |
|-------|---------------|------------------------|
| **langchain** | LLM apps: chains, ReAct agents, tool calling, RAG, 500+ integrations | ✔ |
| **llamaindex** | Data-centric RAG: 300+ connectors, indices, query engines | ✔ |
| **crewai** | Role-based multi-agent teams, sequential/hierarchical execution | 9 issues |
| **autogpt** | Autonomous continuous agents, visual workflow building | 7 issues |
| **a-evolve** | Self-improving agents: LLM-driven evolution against benchmarks | 21 issues |

Pick by intent, not popularity: **build** an agent → langchain / llamaindex / crewai / autogpt; **optimize** an existing one against a benchmark → a-evolve.

## Install

Skills install per-agent, scoped by category. Installation is tracked in `.lock.json` (which agents got which skills, when).

```bash
# clone
git clone https://github.com/orchestra-research/AI-Research-SKILLs.git ~/.orchestra

# skills live under ~/.orchestra/skills/<category>/<skill>/
# point your harness's skill loader at that path, or copy the
# skill folder into your agent's skills directory
```

A skill is complete when it has: a `SKILL.md` with valid frontmatter and a clear "Use when", at least one deep `references/*.md`, and an `issues.md`/`troubleshooting.md` with real symptom→fix pairs.

## Contributing a skill

1. Create `skills/<NN-category>/<skill>/SKILL.md` with full frontmatter and a "When to use / When NOT to use" section.
2. Add `references/` covering API + architecture + examples.
3. **Write `issues.md`** — mine real GitHub issues for the framework; each entry is `## Issue N: <symptom>` → context → solution (with code). This is required, not optional.
4. Keep it framework-accurate: cite upstream docs, version-pin where behavior changed.

## License

MIT unless a skill's frontmatter states otherwise.
