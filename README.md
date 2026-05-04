# SDLC in a Box

A suite of seven Claude skills covering the full software development lifecycle — from blank canvas to shipped release. Each skill owns one phase. Together they form a connected chain where the output of each phase feeds the next.

---

## Skills

| Skill | Phase | Trigger |
|---|---|---|
| `planning` | Pre-code design | "let's build X", "how should we approach" |
| `production` | Implementation | "start coding", "implement the plan" |
| `review` | PR/MR gate | "open a PR", "review this" |
| `distribution` | Release | "ship it", "release this" |
| `edgecases` | Failure mode discovery | "what could go wrong", "edge cases" |
| `testing` | Test strategy | "write tests", "add coverage" |
| `governance` | Data safety | "validate input", "security review" |

---

## How They Connect

```
planning ──► production ──► review ──► distribution
               ▲   │
               │   ▼
            testing + edgecases + governance (run throughout)
```

- **edgecases** plugs in after the plan and before each commit
- **testing** runs during implementation (unit) and at every boundary (integration, smoke, fuzz)
- **governance** runs before every PR and before every release

---

## Bundled Scripts

Each skill ships Python scripts that automate the tedious parts. No external dependencies — stdlib only, cross-platform.

| Script | What it does | Exit |
|---|---|---|
| `planning/scripts/recon.py` | Stack detection, git state, agent frameworks | — |
| `production/scripts/check.py` | Tests, lint, and build for detected stack | 0/1 |
| `production/scripts/docs.py` | AST scan for missing docstrings, types, Args/Returns | 0/1 |
| `review/scripts/pr.py` | Diff stats, size warning, debug artifact scan, PR template | — |
| `distribution/scripts/release.py` | Version detection, semver preview, publish commands | — |
| `edgecases/scripts/scan.py` | Routes, DB access, auth patterns, lifecycle issues | — |
| `testing/scripts/coverage.py` | Test type classification, untested file report | 0/1 |
| `governance/scripts/guard.py` | Injection, deserialization, secrets, SQL, prototype pollution | 0/1 |

Scripts that exit 0/1 are safe to use in CI pipelines and pre-commit hooks.

---

## What Each Skill Enforces

### Planning
Two mandatory greenlight gates before any code is written. Phase 1: Treatment (what and why). Phase 2: Stripboard (ordered task list with dependencies). Outputs `PLAN.md`.

### Production
Executes the Stripboard one task at a time with checks after each unit. Post-Production pass: integration verification → refactor → error handling → tech debt cleanup → documentation → static analysis → Picture Lock.

**Documentation is non-negotiable:** every file, class, method, and function must have a docstring with `Args:`, `Returns:`, and `Attributes:` sections where applicable. All arguments and return values must have type annotations.

### Review
Author self-review + `pr.py` + PR description before opening. Reviewer checklist covers logic, architecture, security, error handling, test coverage, and documentation. Every comment labeled `[BLOCKER]` / `[NIT]` / `[QUESTION]` / `[SUGGESTION]`.

### Distribution
Three phases after merge: Documentation → Pre-release Validation (dry-run, fresh install, staging smoke) → Publish (version bump, tag, publish, post-publish smoke test).

### Edge Cases
Systematic failure mode discovery across nine categories: Input & Boundaries, State & Concurrency, Data Shape, Failure Paths, Authorization, Performance Limits, Configuration & Environment, Deployment Lifecycle, and Runtime Execution Lifecycle (resource leaks, async/await correctness, re-entrancy). Outputs a triaged `EDGECASES.md` (P0/P1/P2/OOS).

### Testing
Four test types, each finding different classes of problems:
- **Unit** — single function, all deps mocked, one per branch
- **Integration** — real infrastructure, isolated per test
- **Smoke** — 5–15 tests against a live instance, run at every deployment
- **Fuzz** — `hypothesis` / `fast-check` / Go `testing.F` for external input handlers

**Non-negotiables:** every test must be run, the full suite must pass, anything the user can invoke must have a test.

### Governance
Data contracts at every trust boundary across five areas: schema enforcement, injection prevention, unsafe deserialization, sensitive data handling, and format normalization. Outputs `GOVERNANCE.md`.

---

## Quick Start

```bash
# Recon an existing project
python3 planning/scripts/recon.py --summary

# Run checks (tests, lint, build)
python3 production/scripts/check.py

# Scan for documentation gaps
python3 production/scripts/docs.py

# Scan for security violations
python3 governance/scripts/guard.py

# Check test coverage by type
python3 testing/scripts/coverage.py
```

---

## Requirements

- Python 3.8+ (scripts use stdlib only)
- Claude with skill loading support
- Stack-specific tools as needed (pytest, eslint, cargo, etc.) — `recon.py` detects what's available

---

## License

MIT — see [LICENSE](LICENSE)
