# Contributing to AgentDyno

## Setup

```sh
git clone https://github.com/sauravGit/agentdyno && cd agentdyno
npm install && npm run build
```

Requires Node 20+.

## Tests

```sh
npm test
```

Runs the full suite (fixtures only — no model download, no network) and must
pass. `npm test` builds first, then runs `node --test test/*.test.js`.

## The standard for claims

Every claim this project makes about a model, tool, or install path must trace
to something that was actually run, not just read about — see `BUILD_LOG.md`
for the standard. That applies to code, docs, and PR descriptions alike.

A grade claim additionally needs a real exam run: `dyno doctor` against a
real model on real hardware. CI cannot do that (no GPU, no downloaded
models), so say where the run happened.

## Branches

- Roadmap specs use the `specs/` prefix (e.g. `specs/spec-001-ci-hygiene`). Other work uses `feature/`.

## Pull requests

- One item per PR. Small and reviewable.
- Link the issue the PR closes.
- Describe what changed, how it was verified, and what was deliberately not
  changed.
- Do not bundle a release, a version bump, or an unrelated fix into a
  feature PR.
