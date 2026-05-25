# REVIEW_PACKET_DAY1.md — KESHAV Core Analyzer

**Date:** Day 1  
**Author:** Pritesh  
**Status:** Core analyzer complete — phases 1–5 built, tested, passing

---

## What I Was Given

A task description and an empty repo. The requirement: build KESHAV, the dependency intelligence layer of the TANTRA system. KESHAV must accept an input contract (tasks, constraint results, propagation results) and return a deterministic output contract (root_cause, resolution_signal, impact_score, severity, timestamp).

No existing code. No scaffolding. Started from scratch.

---

## What I Built Today

The full KESHAV analyzer pipeline — 5 phases, each in its own file, wired together through a single entry point.

```
analyzer/
  blocked_task_detector.py   ← Phase 1
  root_cause_tracer.py       ← Phase 2
  bottleneck_detector.py     ← Phase 3
  action_generator.py        ← Phase 4
  output_structurer.py       ← Phase 5
  analyze_blockage.py        ← entry point, validation, orchestration
```

---

## Phase Breakdown

### Phase 1 — Blocked Task Detection (`blocked_task_detector.py`)

Scans `constraint_results`. Any entry with `is_valid: false` is blocked.  
Returns a **sorted** list — determinism from the first step.

```python
def detect_blocked_tasks(constraint_results) -> list[str]:
    blocked = [e["task_id"] for e in constraint_results if not e.get("is_valid", True)]
    return sorted(blocked)
```

### Phase 2 — Root Cause Tracing (`root_cause_tracer.py`)

For each blocked task, finds the root cause anchored to `unsatisfied_dependencies`.

Rules I established:
- Primary anchor: first sorted `unsatisfied_dependency` entry
- If that dependency is missing from the task list entirely → it is the root cause (ghost dependency)
- If that dependency is itself invalid → BFS deeper to find the deepest invalid node
- If a task has no unsatisfied deps and is itself invalid → it is its own root cause
- `visited` set prevents infinite loops on circular dependencies

This was the hardest phase. Circular deps (T1↔T2) and self-deps (T1→T1) both needed explicit loop guards.

### Phase 3 — Bottleneck Detection (`bottleneck_detector.py`)

Among all blocked tasks, finds the one with the highest `impact_score` from `propagation_results`.  
Tie-break: lowest `task_id` lexicographically — deterministic across all unicode strings.  
Tasks missing from `propagation_results` default to `impact_score = 0`.

### Phase 4 — Resolution Signal Generation (`action_generator.py`)

Single output: `UNBLOCK_DEPENDENCY:<root_cause_of_bottleneck>`.  
No interpretation. No soft signals. One deterministic string.

### Phase 5 — Output Structuring (`output_structurer.py`)

Assembles the TANTRA output contract:

```json
{
  "trace_id": "...",
  "execution_id": "...",
  "root_cause": "T1",
  "resolution_signal": "UNBLOCK_DEPENDENCY:T1",
  "impact_score": 10,
  "severity": "HIGH",
  "timestamp": "2025-07-14T10:00:00Z"
}
```

Severity mapping (deterministic, no interpretation):

| impact_score | severity |
|---|---|
| < 3 | LOW |
| 3–9 | MEDIUM |
| ≥ 10 | HIGH |

---

## Entry Point and Validation (`analyze_blockage.py`)

`analyze_and_recommend(input_data)` is the single public function.

Validation rules I enforced from the start:
- Input must be a `dict`
- `trace_id` required, must be `str`
- `execution_id` required, must be `str`
- On any violation → return `{ "status": "FAIL", "reason": "INVALID_INPUT_CONTRACT", "trace_id": "" }`
- `trace_id` is **never generated** — only passed through from input

Fail-closed from line 1. No partial output on invalid input.

---

## Input → Output Contract

### Input
```json
{
  "trace_id": "upstream-trace-001",
  "execution_id": "exec-001",
  "tasks": [
    { "task_id": "T1", "depends_on": [] },
    { "task_id": "T2", "depends_on": ["T1"] },
    { "task_id": "T3", "depends_on": ["T2"] }
  ],
  "constraint_results": [
    { "task_id": "T1", "is_valid": false, "unsatisfied_dependencies": [] },
    { "task_id": "T2", "is_valid": false, "unsatisfied_dependencies": ["T1"] },
    { "task_id": "T3", "is_valid": true,  "unsatisfied_dependencies": [] }
  ],
  "propagation_results": [
    { "task_id": "T1", "affected_tasks": ["T2", "T3"], "impact_score": 10 },
    { "task_id": "T2", "affected_tasks": ["T3"],       "impact_score": 4  }
  ]
}
```

### Output
```json
{
  "trace_id": "upstream-trace-001",
  "execution_id": "exec-001",
  "root_cause": "T1",
  "resolution_signal": "UNBLOCK_DEPENDENCY:T1",
  "impact_score": 10,
  "severity": "HIGH",
  "timestamp": "2025-07-14T10:00:00Z"
}
```

### Failure (fail-closed)
```json
{ "status": "FAIL", "reason": "INVALID_INPUT_CONTRACT", "trace_id": "" }
```

---

## Tests Written Today

```
tests/test_phase1.py      8 tests  — blocked task detection
tests/test_phase2.py      9 tests  — root cause tracing (including circular, self-dep, ghost)
tests/test_phase3.py      9 tests  — bottleneck detection (tie-break, missing propagation)
tests/test_phase5.py     13 tests  — output structuring (severity bounds, timestamp, contract keys)
tests/test_phase6.py     11 tests  — severity mapping (boundary values, float inputs)
tests/test_validation.py  8 tests  — fail-closed validation (missing fields, wrong types)
```

**58 tests — all passing.**

---

## Edge Cases Handled

| Case | Behaviour |
|------|-----------|
| No blocked tasks | `root_cause: null`, `resolution_signal: null`, `impact_score: 0`, `severity: LOW` |
| All tasks blocked | Highest score wins bottleneck, single signal emitted |
| Circular dependency (T1↔T2) | `visited` set breaks loop; output deterministic |
| Self dependency (T1→T1) | `visited` set breaks loop; `root_cause = T1` |
| Missing dependency (T2→GHOST) | GHOST returned as root cause |
| Task missing from propagation | `impact_score` defaults to 0 |
| Tie on impact_score | Lowest `task_id` lexicographically wins |

---

## What Is Not Done Yet

- TANTRA pipeline layers (RAJYA, Sarathi, Core, Bucket) — not started
- InsightFlow observability — not started
- Flask API — not started
- Full chain execution — not started

KESHAV produces the correct output contract. The downstream layers that consume it are Day 2's work.

---

## Blockers / Questions

- Confirmed with team: `trace_id` must never be generated by KESHAV — only passed through. Enforced.
- Confirmed: single `resolution_signal` only — no list of signals. Enforced.
- Open: what happens when `propagation_results` is missing entirely? Defaulted to empty list — treated as zero impact. Will validate with team tomorrow.
