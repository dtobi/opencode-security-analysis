# opencode-security-analysis

An OpenCode **skill** for full security analysis and penetration testing:
orient on the source, research the relevant vulnerability taxonomy, generate
hypotheses per reviewed function, build a Docker test object, write
documented PoCs, score findings with **CBSS** (Criticality-Based Severity
Scoring), and produce a ranked final report with metrics.

The skill is **task-agnostic** — it governs *how* the audit runs, not *what*
is audited. It works standalone; dispatching the audit to herdr worker agents
is optional (see *Companion skill* below).

## The eight phases

| Phase | What happens |
| ----- | ------------ |
| **0 Setup** | Ask the user three questions up front: model selection (general / uncensored / obliterated — not every model suits security work), persistence (local Git or GitHub), and whether a test object is needed. Then scaffold the results directory **outside the project** and record all decisions in `analysis-plan.md`. |
| **1 Orientation** | Map every external interface from the source itself — entry points, routes, RPC, CLI, plugins, session/cookie layer, backends. |
| **2 Research** | Identify the vulnerability types relevant to this architecture: OWASP Top 10 + language-specific sinks for web apps, agent-OWASP research for agent-based systems, trust boundaries for libraries, privilege boundaries for services. Truly offline systems skip online research — and record that decision. |
| **3 Hypotheses** | Explore the entire codebase; one hypothesis per reviewed function, grouped by component, each with mandatory `file:line` evidence. Critical functions (authentication, authorization, encryption, sessions, deserialization, external-input parsing, database access) get deep line-by-line treatment. Architecture patterns are treated as risk sources. Suspicions trigger deeper investigation. |
| **4 Verdicts + CBSS** | CONFIRMED / REFUTED / VERSION-DEPENDENT per hypothesis, each with a **CBSS ranking** (Critical → Low, criteria in the skill), evidence, and optional countermeasures. |
| **5 Test object** | Docker: research users/permissions/env vars, mirror the real environment, verify the instance runs before trusting any evidence. |
| **6 PoCs + tools** | Dedicated `pocs/` folder (+ `tools/` for reusable exploit scripts). Every PoC: idempotent, prints PASS/FAIL with evidence, error-handled (never blind execution), documented in a matching `.md`, core attack code clearly commented. Effective payloads — run `ls`, read cookies, observe server-side side effects — not echo toys. |
| **7 Live testing** | Baseline run *without* attacks first, then with. The deviation between baseline and attacked run *is* the finding's live evidence. Screenshots where they help. |
| **8 Final report** | Executive summary ranking all findings by CBSS, per-finding evidence + PoC references + countermeasures, coverage statement, and **metrics**: runtime, tokens consumed, vulnerabilities checked vs confirmed vs refuted vs PoC-passed. |

## Install

Copy the skill into OpenCode's global skills directory:

```sh
mkdir -p ~/.config/opencode/skills/security-analysis
cp skill/security-analysis/SKILL.md ~/.config/opencode/skills/security-analysis/SKILL.md
```

Then start a new OpenCode session (or restart) so it is discovered.

## Companion skill (optional)

When the audit is dispatched to worker agents in herdr panes, the
[herdr-orchestration](https://github.com/dtobi/opencode-permission-wake)
skill governs serial execution, permission wakes (`HELP:` / `DECISION NEEDED:`
/ `DONE`), and reconciliation. This skill works without it — a solo
orchestrator runs all phases directly. The two skills are independent:
neither requires the other, and each can live in its own repository.

## License

MIT