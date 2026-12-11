# Spec 003 — `dyno doctor --json` + exit codes

Status: ready for Claude Code handoff Dec 11, 2026. Owner: Claude Code (Paul's Mac) — needs real models. Mica reviews, opens the PR, merges on green CI.
Roadmap: v2 Phase 0, critique item 2.2.

## Goal

Make the doctor verdict machine-consumable so CI and scripts can gate on it. Today doctor prints human lines and exits 0 whenever the exam runs, even on grade F. Scan and fit already support `--json`; doctor does not.

## Scope

- `dyno doctor --json`: print ONLY the ExamReport JSON to stdout (no human lines). Same object already saved to `~/.magix-box/reports/<modelId>.json`. Follow the existing `--json` pattern in `src/cli.ts` (scan ~line 40, fit ~line 53).
- Exit codes: 0 = grade A or B (agent-ready/usable); 1 = grade C or F (not agent-ready); 2 = exam could not run (no server, model error, server unreachable).
- Keep saving the report file exactly as today. Keep the human output byte-identical when `--json` is absent.
- Add tests in `test/*.test.js` covering: `--json` output parses and contains grade + 5 probe results; exit-code mapping for A/B/C/F (stub `runExam` or the grade function, not a live model); `--json` prints nothing else to stdout.
- Update the command reference in `README.md` (doctor line) and the CLI help text (`src/cli.ts` ~line 339) to document `--json` and the exit codes.

## Non-goals

- No changes to probe logic, grading thresholds, or the ExamReport shape. No `--json` for other commands in this spec. No CI changes.

## Acceptance criteria

- `dyno doctor --json` prints parseable JSON with grade + results[5] and nothing else on stdout.
- Exit codes match the mapping above for A/B/C/F and for a failed run.
- `npm test` passes; `npm run build` passes.
- README + help text document the flag and codes.

## Verification (on Paul's Mac, real models — Claude Code runs this)

- Start a server with a model that grades well, run `dyno doctor --json`, confirm the JSON parses and exit code is 0.
- Run against a model that grades low (the repo's own record: Qwen2.5-Coder-7B graded F on this laptop class) and confirm exit code 1.
- Run with no server running and confirm exit code 2.
- Record the model, grade, and exit code for each run in the PR description.

## What not to change

- No probe or grading changes. No changes to `saveReport` or the report file format. No changes to serve/connect.

Branch: `specs/spec-003-doctor-json` (from main). Push the branch when done — Mica's watcher picks it up from GitHub.
