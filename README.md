# PSDR Workflow

**Problem -> Solution -> Decision -> Result**

PSDR is a lightweight, Git-native workflow for managing AI-assisted software development and research engineering. It turns open-ended work into a traceable loop of problem records, solution proposals, explicit decisions, and execution results.

The goal is simple: when humans and LLM agents work together on a complex project, every important change should leave a readable trail.

## Why PSDR

LLM-assisted development is fast, but it can become hard to control:

- requirements drift across long conversations;
- agents repeat old mistakes because decisions are not recorded;
- experiments produce logs, patches, and guesses without a clear conclusion;
- reviewers cannot tell why a route was chosen or rejected;
- future sessions lose context and restart from scratch.

PSDR addresses this by making the reasoning path explicit and version-controlled.

## Workflow

| Stage | Folder | Purpose |
|---|---|---|
| Problem | `PRB/` | Record observed facts, impact, and initial hypotheses. Avoid jumping to solutions. |
| Solution | `SUG/` | Propose candidate approaches, tradeoffs, risks, and validation plans. |
| Decision | `DEC/` | Commit to one route, define scope, exclusions, owners, and acceptance criteria. |
| Result | `RES/` | Record what happened, evidence, tests, residual risks, and follow-up work. |

The intended flow is:

```text
PRB -> SUG -> DEC -> RES
```

If a result fails, the loop can return to `SUG` or create a new `PRB`.

## Contents

```text
.
├── META/
│   ├── INDEX.md
│   ├── SKILL-PSDR.md
│   └── 规范-PRB-引用提问流.md
├── PRB/
├── SUG/
├── DEC/
├── RES/
├── templates/
│   ├── PRB.md
│   ├── SUG.md
│   ├── DEC.md
│   └── RES.md
├── init.py
└── README.md
```

This repository currently provides the template kit. A CLI may be added later.

## Quick Start

Initialize a PSDR review tree in another project:

```bash
python init.py /path/to/your-project --name PSDR-Review
```

Or copy the folders manually:

```bash
cp -r META PRB SUG DEC RES templates /path/to/your-project/PSDR-Review
```

Then create your first problem record:

```text
PSDR-Review/PRB/PRB-001-short-title.md
```

## Minimal Example

```markdown
# PRB-001: API response schema is unstable

**Date**: 2026-06-10
**Status**: [OPEN]
**Type**: Backend / API
**Links**: SUG-001

## 1. Facts

The same endpoint returns different field names in streaming and non-streaming modes.

## 2. Impact

Frontend integration requires duplicated parsing logic.

## 3. Initial Hypotheses

1. Contract and implementation evolved separately.
2. Backward compatibility code was added without a final decision record.

## 4. Next Evidence

Collect current OpenAPI schema, frontend parser code, and recent commits touching the endpoint.
```

## Document Rules

Recommended file naming:

```text
PRB-001-short-title.md
SUG-001-short-title.md
DEC-001-short-title.md
RES-001-short-title.md
```

Recommended status values:

```text
[OPEN]
[ACTIVE]
[SOLVED]
[DEFERRED]
[OBSERVED]
[OBSOLETE]
```

Recommended writing rules:

- Keep `PRB` factual. Do not hide solutions inside the problem record.
- Put options and tradeoffs in `SUG`.
- Put final scope and acceptance criteria in `DEC`.
- Put command outputs, logs, test results, and residual risks in `RES`.
- Keep links between records explicit.
- Prefer small loops over large, vague documents.

## Human-In-The-Loop By Design

PSDR is not intended to fully automate engineering decisions. It is a structure for human-led, LLM-assisted work.

Useful patterns:

- Ask an LLM agent to write a `PRB` before proposing a fix.
- Ask a second agent to review a `SUG` and challenge assumptions.
- Require a `DEC` before implementing high-risk changes.
- Require a `RES` after implementation, including commands, tests, and evidence.
- Use `META/INDEX.md` as the project map for future sessions.

This helps agents resume context without replaying the whole conversation.

## Roadmap

Planned directions:

- `psdr init` to initialize a review tree.
- `psdr new prb|sug|dec|res "title"` to create numbered records.
- `psdr index` to rebuild `META/INDEX.md`.
- `psdr validate` to check missing links, duplicate IDs, invalid states, and broken references.
- `psdr scan` to summarize project structure and provide code context for new records.
- Optional AST-based analysis for Python and other languages.

## Public Scope

This repository is intended to contain only:

- the PSDR workflow description;
- reusable templates;
- initializer scripts;
- future CLI tooling;
- sanitized examples.

It should not contain private project records, company documents, raw experiment logs, secrets, checkpoints, or personal data.

## License

MIT License.
