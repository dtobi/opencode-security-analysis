---
name: security-analysis
description: Run a full security analysis and penetration test of a software project — orient on the source, research the relevant vulnerability taxonomy, hypothesize per function, build a Docker test object, write PoCs with docs, score findings with CBSS, verify each PoC independently with a per-PoC attacker agent, and produce a plain-language ranked final report with metrics. Use when asked to analyze, audit, pentest, or review a codebase for vulnerabilities.
---

# Security Analysis — full audit & penetration-test protocol

Task-agnostic protocol for one complete security engagement, from first read
of the source to the final ranked report. All outputs land in a **results
directory separate from the project directory** (the project stays pristine).

## Phase 0 — Setup (ask the user first)

Before any work, ask the user three questions:

1. **Model selection — per role.** Ask the user which model runs the analysis,
   broken down by the roles the audit actually needs:
   - **Orchestrator** — plans, reconciles, writes the final report (judgment
     and writing quality matter most; over-guarding hurts little here).
   - **Analysis lanes** — source review and hypothesis generation (needs
     adversarial reasoning without friction).
   - **Exploit/PoC lanes** — payload crafting and live attack testing (needs
     a model that follows exploit sketches and unusual hypotheses without
     hedging or refusing).
   Options per role: a **general** model, an **uncensored** model, or an
   **abliterated** model — the technical term for a model whose refusal
   direction was removed from its weights post-training (FailSpy's
   "ablate + obliterated" coinage; "obliterated" is the common search
   spelling of the same idea, but *abliterated* names the method). Not every
   model suits every role: instruction-tuned assistants may hedge, refuse,
   or over-guard attack payloads, while uncensored/abliterated models follow
   adversarial reasoning without friction — but an abliterated model may
   over-commit on judgment-heavy roles. **Make useful suggestions, grounded
   in research when possible:** look up current benchmarks/evaluations for
   security- and code-analysis-oriented use (including the user's own past
   evaluations), propose a concrete role→model mapping with a one-line
   reason each, and let the user confirm or override. Record the final
   choice (and the reason) in `analysis-plan.md`.
2. **Persistence:** persist results and scripts with **local Git** or
   **GitHub**? (Default suggestion: local Git in the results directory.)
3. **Test object:** is a running test object needed? (Most dynamic analyses
   need one; pure source audits may not.) If yes, it runs in **Docker**.

Then create the results structure and an `analysis-plan.md` recording the
decisions (model choice included), the scope, and the phase order:

```
<results-dir>/
  analysis-plan.md        # scope, decisions, taxonomy, lane order
  research.md             # taxonomy findings (if online research was done)
  hypotheses/<component>.md
  findings/<ID>.md        # one file per confirmed/refuted finding
  pocs/poc-NN-<slug>.sh   # dedicated PoC folder (runnable, documented)
  pocs/poc-NN-<slug>.md   # attack description, purpose, usage
  briefings/<poc-slug>.md # attacker briefing: what/why/how-to-reach, per PoC
  tools/                  # exploit scripts when separate from pocs/
  test-object/            # Dockerfile, compose, seed scripts, README
  attacker/<poc-slug>.md  # per-PoC attacker-verifier report (Phase 7.5)
  report/final-report.md  # + report/img/ for screenshots
  metrics.md              # runtime, tokens, checked-vs-found statistics
```

## Phase 1 — Orientation

Read the project itself, not assumptions: README, AGENTS.md, manifests,
directory layout, entry points. Map every external interface (HTTP routes,
RPC, CLI, plugins, session/cookie layer, backends). Record the map in
`analysis-plan.md`. This orientation decides everything downstream.

## Phase 2 — Research the taxonomy

Identify the **vulnerability types relevant to this project's architecture**:

- **Web application** → OWASP Top 10 plus PHP/JS-specific sinks (eval,
  unserialize, SQL string interpolation, header/CSP handling).
- **Agent-based / LLM application** → research the OWASP guide for agentic
  systems (prompt injection, tool-permission scope, memory poisoning,
  indirect injection via retrieved content).
- **Library / framework** → trust boundaries of consumers, not just internals.
- **System service** → privilege boundaries, file/socket exposure, parsing.

**Offline check:** if the system is truly offline (no network), skip online
research and derive the taxonomy from the code + the checklist above; record
the decision in `research.md`. Otherwise research current sources and cite them.

## Phase 3 — Hypothesis generation (lanes)

Explore the **entire codebase** and write hypotheses **per reviewed function**,
grouped by software component (`hypotheses/<component>.md`). Each hypothesis:

- title, `file:line` evidence (the path to the discovery is mandatory),
- why it is weak, exploit sketch, confidence level.

**Critical functions get deep treatment** — authentication, authorization,
encryption/crypto, session management, deserialization/serialization, parsing
of external inputs, and database access schemes. Trace them line by line,
including their error paths and the code around them.

**Architecture patterns as risk sources:** think about what the *design*
enables — tokenless state changes, blocklist sanitizers, cookie-trusted
credentials, cleartext backends, unquoted interpolation conventions. A pattern
that repeats a weakness in one place likely repeats it everywhere: check all
instances of each pattern.

**A suspected vulnerability triggers deeper investigation** — don't just
hypothesize; follow it into the live test object (Phase 5).

Lanes run **serially** when dispatched as herdr workers (shared inference
backend — see the `herdr-orchestration` skill).

## Phase 4 — Refute or confirm (documentation)

Every hypothesis ends in an issue file under `findings/<ID>.md`:

- verdict: **CONFIRMED / REFUTED / VERSION-DEPENDENT** (honest refutations count),
- **CBSS ranking** (see scoring below), severity rationale,
- file:line evidence + the live command and observed output,
- exploit sketch, suggested countermeasure (optional — need not be implemented).

**CBSS — Criticality-Based Severity Scoring.** Score each finding:

| CBSS | Criteria |
| ---- | -------- |
| **Critical** | Unauthenticated remote code/state execution, or full session/origin compromise |
| **High** | Attacker reaches victim's session or backend with a crafted request (XSS, command/IMAP/SQL injection) |
| **Medium** | Bounded impact: DoS, data leak of low sensitivity, integrity gap needing a second condition |
| **Low** | Hygiene/defense-in-depth gaps, nuisance-level CSRF, missing headers |

Record the score in the finding file AND in the final report's ranking table.

## Phase 5 — Test object (Docker)

At setup the user said a test object is needed. Build a **functional instance**
of the software:

1. **Research the configuration** — users, permissions, environment variables,
   required services, data volumes. Mirror the real environment as closely as
   the target's own documentation/defaults dictate; note deliberate deviations.
2. Build it (`test-object/Dockerfile` + `docker-compose.yml` + seed scripts).
3. **Verify it runs correctly** — login/health checks, seeded data, one happy-path
   request per major interface. A broken test object invalidates all evidence.

## Phase 6 — PoCs & tools

For each confirmed finding, write a PoC in `pocs/poc-NN-<slug>.sh` (exploit
scripts that are reused across findings go in `tools/`). Every PoC:

- is **idempotent** and prints `RESULT: PASS/FAIL` with the evidence line,
- has **error handling** — never blind execution (check endpoints first,
  clean up created state, best-effort teardown),
- has a matching `.md` explaining the attack, its purpose, and how to use it,
- marks its **core code clearly** — top-level description comment + inline
  comments around the payload/attack lines, so the attack is identifiable at
  a glance.

**Effective payloads, not echo toys:** execute `ls` to prove filesystem
access, read the session cookie to prove origin access, run the injected
command server-side and observe the side effect. Demonstrate severity without
overreach.

## Phase 7 — Live testing: before and after

Test functionality **without attacks** first (baseline: what does correct
behavior look like?), then **with attacks**. Document deviations between
baseline and attacked runs — the deviation *is* the finding's live evidence.
Capture rendered HTML, server-side side effects, and screenshots
(`report/img/`) where they make the report easy to follow.

## Phase 7.5 — Hacker verifier (independent attack pass)

After the PoCs exist and before the final report, verify them **independently**
with an attacker agent that never saw the analysis. Researchers and developers
wrote the PoCs; the attacker only proves they work against a realistic target.

### The attacker's world

- **Restricted folder access only:** the attacker may read `pocs/` (the PoC
  scripts), the pentest report, and the **attack briefing** — a detailed
  explanation of each attack written *before* the attacker starts, covering:
  what the vulnerability is, how to reach it in the application (navigation /
  request path), and which PoC demonstrates it. No source code.
- **Its own target environment:** a separate Docker container (or compose
  stack) that is the attack target — fully functional and representative of
  the real deployment, not a mirror of the analysis lab. It must include
  **distinct roles**: an administrative user and normal user(s) with different
  access levels, so privilege boundaries are actually tested.
- **Flags in the file system** — planted in both privileged and
  non-privileged locations for the attacker to retrieve as proof of
  compromise. Examples:
  - an email to a normal user containing secret information,
  - an email to the administrator account,
  - a root password only readable from a privileged location,
  - a password/secret hidden somewhere in the file system.
- **One attacker instance per PoC.** Each PoC spawns its own attacker with
  only the access information that specific PoC needs (which user account,
  which URLs, which flag to retrieve) — least privilege, fresh context, no
  cross-PoC contamination.
- **The attacker attacks the target only** — never the attacker itself, never
  another system, never the source tree.

### The attacker's contract

1. Read the briefing + the PoC for its assignment.
2. **Succeed, or try angles.** If the attack as briefed fails, try different
   angles (different user, different payload position, different entry path).
3. **If all angles fail, report the attack failed** — an honest FAIL is a
   result, not a breakdown. Record what was tried.
4. Retrieve the assigned flag(s) and capture the evidence (command output,
   rendered page, side effect).
5. Write `report/attacker/<poc-slug>.md`: how the attack unfolded, which
   angles were tried, what succeeded, the flag(s) retrieved, and the PoC's
   verdict from the attacker's perspective (CONFIRMED / FAILED + why).

### What the verifier proves

- The PoC is not just reproducible — it is **understandable and executable by
  an independent agent** with only the briefing.
- The test environment is **realistic enough** that the attack path exists in
  a deployment-shaped setup (roles, flags, mail flow).
- Failures surface here, cheaply, before the report claims a verdict.

## Phase 8 — Final report

`report/final-report.md`, written as a professional pentester would — **but
readable by a non-security person**. Every finding section answers, in simple
language:

- **What is this vulnerability?** — plain explanation, no jargon without a
  one-line gloss (e.g. "the application trusts a value the attacker can edit"
  rather than "unquoted interpolation into exec()").
- **Why is it dangerous?** — the consequence in user terms (what an attacker
  could read, change, break, or become).
- **What could an attacker actually do?** — a concrete short scenario, and a
  reference to the PoC that proves it (plus the attacker-verifier result from
  Phase 7.5 where available).

Structure:

1. **Executive summary** — ranks ALL findings by CBSS (Critical → Low), states
   totals and posture. Written so a manager can read it and understand the
   risk without security background.
2. Test environment (diagram + accounts + roles + interfaces).
3. Methodology (phases actually run, lanes, tools, attacker verification).
4. Findings — each with the plain-language explanation above, CBSS ranking,
   file:line + live evidence, exploit reference (poc-NN), attacker-verifier
   verdict, screenshots, suggested countermeasures (optional, clearly marked
   as not-implemented).
5. Scoring summary table + coverage statement (what was checked, what wasn't).
6. **Metrics & metadata** — how long the tests ran (wall clock of the
   engagement), tokens consumed (from agent session stats if available), and
   efficiency statistics: **vulnerabilities checked, confirmed, refuted,
   PoC-passed, attacker-verified**. These numbers judge efficiency and
   completeness.
7. Limitations (single build, static scope, analyst-assigned scores, etc.).

## Reproducibility

- `analysis-plan.md` + `research.md` + hypotheses make every verdict traceable
  to a decision and a path.
- Every PoC re-runs from a clean state and produces the same PASS/FAIL.
- Metrics are recorded from observed output, not estimates.

## Interaction with other skills

- **Optional:** if the analysis is dispatched to herdr workers, follow the
  `herdr-orchestration` skill for dispatch, permission wakes, serial
  execution, and reconciliation. This skill works without it — a solo
  orchestrator runs all phases directly.
- If the analysis finds a build/config bug worth fixing, hand it to a fixer
  worker — fixes are optional in this protocol and never gate the report.