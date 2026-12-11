# AgentDyno as a Suite — Roadmap v2 (ADOPTED — working roadmap)

Date: December 11, 2026 — v2, adopted Dec 11, 2026 as the working roadmap
Based on: AgentDyno Suite Roadmap v1 (Dec 11, 2026), plus the open-source AI engineer critique and the sparring session later the same day.
Sources re-checked live Dec 11, 2026: AgentDyno README and THESIS.md, Google Cloud docs "Supervised and distillation fine-tuning for open models" (https://docs.cloud.google.com/gemini/platform/models/capabilities/tuning/open-model-tuning).

**Status: ADOPTED Dec 11, 2026 as the working roadmap (v1 preserved untouched at `agentdyno-suite-roadmap.md`). Nothing in v2 is an implementation decision — it is the plan, not a build order. Three open decisions are marked OPEN below — v2 does not settle them.**

## Decisions log
- **Dec 11, 2026 — v2 adopted** as the working roadmap, replacing v1.
- **Dec 11, 2026 — Codex and Claude Code will not be pursued** as connect targets. Claude Code: Anthropic's position on non-Anthropic backends is still unanswered (#5577), and the decision is now a deliberate non-pursuit, not a holding position. Codex: it speaks the Responses API, which the managed server does not serve — not pursued. Agent connector shortlist is now OpenCode, Aider, and Continue as candidates; Amazon Q Developer and Kiro are closed (no custom endpoint setting), so they are out as well.
- **Dec 11, 2026 — 2027-trends tiers folded into v2 (Section 6)** with dependency sequencing: Tier 1 trust the grade, Tier 2 what the grade covers, Tier 3 where the grade goes.
- **Dec 11, 2026 — Hybrid development model adopted.** Mica owns the lifecycle end to end (roadmap, specs, review, CI, releases, triage, reporting); Claude Code on Paul's Mac implements from Mica's specs and verifies against real models; Paul approves every merge and release. Operating model: `workspace/your_files/agentdyno-dev/operating-model.md`. First item: Spec 001 (CI + repo hygiene), owned by Mica.

## What changed from v1

1. **Critique added as a punch list** — the six changes an open-source AI engineer would make first, in order (Section 2).
2. **Phase 4 rewritten as a concrete Google connector** — Google's managed open-model tuning replaces the vague "regression testing" idea (Section 3). The loop is now specific: tune on Google → export → convert to GGUF → serve locally → `dyno doctor` grades the student → deploy to agents only if it passes.
3. **Sparring positions recorded, not settled** — dashboard as home, Goose/Cline as connectors vs. removal, VS Code extension freeze, LAN mode as the cut candidate (Section 4).
4. **Phase 0 extended** — the critique items that belong before any expansion are now entry requirements, not Phase 6 polish.
5. **2027-trends tiers added with dependency sequencing (Section 6)** — Tier 1 (trust the grade), Tier 2 (what the grade covers), Tier 3 (where the grade goes), ordered by what each item depends on, with parallel tracks named.

The v1 verdict stands unchanged: **yes, but only as an orchestrator and verifier, never as a reimplementation suite.** The moat stays the exam; the suite is the delivery vehicle.

---

## 1. Verdict (unchanged from v1)

FIT IS SOLVED, TRUST IS NOT. No tool verifies, on the user's actual machine, that a model/quant/context combination can reliably execute agentic tool calls before wiring an agent to it. That logic extends to every layer: interfaces, gateways, vector stores, trainers and frameworks are all solved by incumbents; proving the *assembled* stack works on your machine is not solved anywhere.

Non-goals (unchanged): no native chat UI, no gateway rebuild, no native vector DB / trainer / framework. The standalone bench (`dyno doctor`) stays independently usable forever.

Suite principle (Paul, Dec 11, 2026 — unchanged): **opinionated default, open escape hatch.** At every layer, prepackage something out of the box *or* give the user a connector to bring what they already use. Rules from v1 still apply: the default is the verified path; every connector implements a small explicit contract; the grade carries a capability note for what the backend could not prove; connectors are opt-in and local-first; `dyno stack status` is core, not a Phase 6 nice-to-have.

---

## 2. Critique — what changes first (open-source AI engineer review, Dec 11, 2026)

Fact-checked against the code and README live Dec 11, 2026. Verdict on over-engineering: **no, not at the core** — 3,256 lines across 18 source files, two runtime dependencies; the exam itself is 299 lines. That is lean for what it does. The risk is scope creep at the edges, and the suite is where that risk lives. The "never reimplement" rule is the guardrail.

In priority order:

### 2.1 The repo looks dead — and for a trust product, that is fatal
- 0 stars, last commit July 31, 2026 — four months stale at review time.
- Nobody adopts a verification tool from a repo that looks abandoned, however good the code is. Ship something to revive the pulse.
- Same fix first: the site still names Claude Code / OpenCode / Aider while the README says Goose / Cline. A trust product cannot contradict itself. (Already a Phase 0 item in v1; now ranked #1.)

### 2.2 `dyno doctor` needs `--json` and exit codes
- Scan and fit have `--json`; doctor does not, per the command reference.
- The verdict has to be machine-consumable so a CI gate can consume it. That is the enterprise integration point — and it is the patent (US 64/191,911) as downstream gating, in product form.
- **New Phase 0 requirement.**

### 2.3 The 8-model catalog is the weakest link
- The fit math is genuinely honest — real KV geometry from config.json, GQA rewarded — but it answers "which of these 8," not "which model."
- It has to go dynamic (querying Hugging Face / Ollama live) or at least much larger.
- Unify `dyno pull` across backends: today Ollama models still have to be pulled via the Ollama CLI first.
- **New Phase 0 requirement.**

### 2.4 Probes are fixed to the coding-agent shape
- P2's "9 tools" is arbitrary; 15 tok/s for an A is a laptop heuristic.
- Enterprise needs parameterized probe packs — custom tool sets, domain tasks — and configurable thresholds.
- **New Phase 0/5 requirement:** probe packs become a design item before Phase 5, not during it.

### 2.5 The Goose install pipes `curl | bash`
- It is the official path and it is logged, but a tool whose brand is "prove it" should not curl-pipe an install script without pinning the hash or making it explicit opt-in. For enterprise, that is a finding.
- **New Phase 0 requirement:** pin the hash or make it explicit opt-in.

### 2.6 Make the grade replayable, not just a letter
- Certificates exist as saved reports — good. But the verdict should be a hashable artifact: prompts, responses, timings, so a third party can re-run and reproduce the grade.
- That is deterministic verification and replay — literally the patent.
- **New Phase 0 requirement:** a replayable grade artifact ships with the exam, before the suite grows.

### Scope already crept — the three to watch
- **LAN / remote mode** (108 lines): a second product — mDNS discovery, a bearer-token control plane, network exposure. The thesis is "prove it on your machine." Park it. See Section 4 — candidate cut.
- **The Aider leaderboard** (147 lines): honest design — it refuses to fake a match — but Aider's board skews to big API-hosted models, so the 8-model catalog mostly gets "no external data," plus a network fetch inside an offline-first tool. Either source small-model evals or cut it.
- **Dashboard, VS Code extension, chat participant:** justified as distribution, but they are the maintenance surface. Keep them thin — they are today; the API reuses the same logic as the CLI. See Section 4 for the dashboard call.

---

## 3. Google open-model tuning — the Phase 4 connector (replaces v1 Phase 4)

Paul's point, Dec 11, 2026: Google's managed tuning service changes the equation for the enterprise moonshot — help enterprises adopt open-weight models with the right tools and agents. Verified against Google's docs live Dec 11, 2026. He is right, and the sharp edge is **distillation**.

### What Google offers (verified)
- Managed supervised fine-tuning (full + LoRA) and distillation fine-tuning for open models: Gemma, Qwen, Llama, MedGemma, GLM.
- Distillation: a big teacher transfers reasoning into a small student. Teacher supported: GLM 5.2 MaaS. Students supported: Qwen 3 4B / 8B / 14B / 32B and Gemma 3 1B / 4B / 12B / 27B IT.
- Tuned weights land in the user's Cloud Storage bucket as safetensors. Google's docs state explicitly: "you can also export the tuned model from Cloud Storage and deploy it elsewhere."
- Google's own docs end with "Evaluate the tuned model" as the next step — and their eval is generic validation loss, not agentic.

### The loop this closes
**Tune on Google → export → convert to GGUF → serve locally → `dyno doctor` grades the student → deploy to agents only if it passes.**

Distillation is notorious for breaking tool-calling: the student mimics reasoning traces but loses tool discipline. Nobody verifies the distilled student still drives tools. AgentDyno is the agentic eval Google's flow is missing.

### Honest limits (Google side, verified)
- Mostly text-only; 8k context (12k for Qwen); a fixed model list — no Mistral, DeepSeek, or OLMo in the supported list checked.
- Billed per training token (tokens × epochs) plus teacher API calls for distillation, plus Cloud Storage and prediction charges. Default quota: one concurrent tuning job per project.
- The enterprise pitch has to price the managed path against the free local path, not pretend both are free.

### Phase 4, rewritten
- **Do not build a trainer.** Build a connector: `dyno tune` submits the tuning job (SFT or distillation), fetches the artifacts from Cloud Storage, converts to GGUF, and runs `doctor --before/--after` — base model vs. tuned student, diff the grades.
- The trainer stays Google's; the verdict stays AgentDyno's.
- Entry gate: the exam is stable enough that a grade diff is meaningful (same probes, same rubric, same machine) — plus the replayable grade artifact from Section 2.6, so a before/after diff is auditable.
- Exit gate: a distilled student that silently lost tool-calling is caught by the diff before any agent is wired to it. A student that kept tool-calling ships with a certificate.
- Non-goal: training code, datasets, hosting, or a Google-specific UI. The connector is one tuning provider; Unsloth / Axolotl remain the local path under the same `--before/--after` interface.

### What this does to the moonshot
The enterprise story becomes concrete and sellable as a service, not a slogan: **"Tune on Google, verify with AgentDyno, deploy with proof"** — and the certificate is the audit artifact. The tech earns the right to that pitch; the repo's pulse (Section 2.1) and a support story are what let anyone buy it. That support story is Eclectic's services arm, as in v1 Phase 6.

---

## 4. Sparring — open decisions (Dec 11, 2026)

Paul asked Mica to spar, not agree: "you have full right to question me on my thought process… so that it turns into most reputable repo in github." These are recorded as open, with both sides stated. **None is settled in v2.**

### OPEN — Dashboard as the home
- **Agreed direction:** the dashboard is the most important surface for where this is going. The CLI is the engine, but the dashboard is the cockpit — the only surface that can show all nine layers, health, grades, certificates, and the connect step in one place. For the enterprise story it is also the audit surface: the grades and the proof live there.
- **Caveats:** today the dashboard is loopback-only and co-started with serve — it needs to become a first-class home, not a view that happens to exist, before it can carry that weight. And do not let it eat the CLI: the audience is terminal-native developers; the CLI is how they meet the tool.
- **Proposed in v2:** pull the dashboard forward from Phase 6 — full stack status, exam history, certificates, connect UI — as a Phase 0/1 companion, not a last-phase surface. Needs Paul's call.

### OPEN — Remove Goose and Cline support?
- **Paul's proposal:** remove Goose and Cline support, and the VS Code plugin, on the basis that the tools layer could be separate. Dashboard is the most important surface.
- **Mica's counter (not agreed):** generalize, don't remove. The steelmanned case for removal is real — the thesis is verification, not wiring agents; Goose and Cline change CLIs and config formats, so every upstream change breaks AgentDyno; Cline's settings step is already manual because Cline exposes no automatic fill; hardcoding two agents contradicts the connector principle.
- **But:** removing them breaks the product's payoff. The promise is "prove it works *before you wire up an agent*." `dyno setup` ends with a connected agent — the demo moment, the thing that makes someone star the repo. Take that away and the journey ends at a letter grade and a "good luck." A verifier that prints a grade is a library; a verifier that ends with a working agent is a product.
- **Framing correction:** Goose and Cline are not a layer in the stack. The nine layers are infrastructure. Coding agents are the *consumers* of the stack, not a layer in it. The suite serves agents; it does not contain them.
- **Counter-proposal in v2:** turn `dyno connect` into a connector, per the principle in Section 1. Goose and Cline ship as the two built-in connectors — the prepackaged defaults — and the contract is published so anyone can add OpenCode, Aider, or whatever comes next. (Claude Code and Codex are explicitly not pursued — see Decisions log.) Everything Paul wanted (no hardcoding, no owning someone else's agent, the stable `8403/v1` gateway as the interface) with the payoff kept.
- **The question back to Paul:** if `dyno setup` no longer ends with a connected agent, what does it end with? If the answer is "a grade and the config to paste somewhere," that is the moment the product stops being a product and starts being a benchmark — and benchmarks do not become the most reputable repos.
- **Also at stake:** Goose and Cline are the only two battle-tested proofs that the exam's grades correspond to agents that actually work. Removing them throws away the only end-to-end evidence the project has.

### OPEN — VS Code extension: freeze, not remove (yet)
- Mica's call: closer to Paul than on Goose/Cline, but not yet. The extension is a thin wrapper around the dashboard, and the @agentdyno participant mostly duplicates CLI commands. Its real value now is discovery: the marketplace is a distribution channel, and it is where coding-agent users live.
- **Proposed in v2:** freeze it — no new features, maintenance only — and revisit removal once the dashboard has a proper connect UI and the extension's unique value shrinks to zero. Removing it now, before the dashboard can replace what it does, is a step backward in reach for no savings; it is already thin.

### OPEN — LAN mode: the cut candidate
- Mica's call: this is the scope creep actually worth cutting. 108 lines, a second product, no payoff for the thesis. Park or cut it; it is not the thing to defend.
- Needs Paul's call — it was not discussed as a removal in the sparring; it is proposed here.

---

## 5. Roadmap v2 — phases (changes vs. v1 marked)

### Phase 0 — Harden the bench (do this first, regardless) — EXTENDED
v1 items, plus the critique items that belong here:
- Fix the site/README drift (now #1 priority — Section 2.1). Ship something to revive the repo pulse.
- `dyno doctor --json` + exit codes (2.2) — machine-consumable verdict for CI gates.
- Dynamic / much larger catalog, unify `dyno pull` across backends (2.3).
- Pin the Goose install hash or make `curl | bash` explicit opt-in (2.5).
- Replayable, hashable grade artifact: prompts, responses, timings (2.6).
- Decide the Aider leaderboard: source small-model evals or cut it (2, scope watch).
- Decide LAN mode: park or cut (Section 4).
- `dyno setup` truly one-command; test the Windows path; `dyno doctor` as a callable library/API (v1 items, unchanged).
- Connector manifest: a declarative file describing what is connected per layer, what the exam grades against (v1, moved earlier — it belongs in Phase 0 once connectors exist).
- Eval rigor (Section 6, Tier 1): publish probe methodology, report variance.
- Delegated identity field in the grade artifact (Section 6, Tier 2).

Exit gate (extended): a fresh-machine install + `dyno setup` + `dyno doctor` runs end-to-end with zero manual steps except model choice, on macOS, Linux, and Windows — **and** the doctor verdict is consumable as JSON with an exit code, and reproducible from the saved artifact.

### Phase 1 — Gateway: extend the proxy you already own — UNCHANGED
Fallback chains ordered by doctor grades, per-model routing rules with logging, usage/spend logging, LiteLLM behind the proxy as an optional hosted route. Cost-per-task reporting lands here too (Section 6, Tier 2). Entry: Phase 0 exit gate met. Exit: kill the active model mid-call, traffic moves to a verified fallback with no agent reconfiguration.

### Phase 2 — Interfaces: bundle, don't build — UNCHANGED
`dyno stack up` installs Open WebUI pointed at the verified server, preconfigured; evaluate Jan as the alternative bundled UI; extend the exam to the chat path. Entry: Phase 1 shipped. Exit: a novice runs one command and gets a working chat UI on a verified model, and `dyno doctor` can grade the UI path.
- **Enterprise interface candidate (Paul, Dec 11, 2026): CopilotKit's OpenBot.** Self-hostable AI-coworker workspace (MIT template, alpha, ~13k stars): each Bot is an AG-UI endpoint with its own computer, and every action passes a policy gateway with an audit row. The model is bring-your-own, so the agents inside it connect via their own model config — no direct AgentDyno connector. The fit is the pairing: AgentDyno verifies the model can drive tools; OpenBot governs and records every action the agent takes. Certificate + audit trail is the enterprise trust story. Watch, don't build to it yet — alpha, and durable threads/memory need separately-licensed CopilotKit Intelligence. The other project of the same name (nightly-labs desktop shell) is not a fit: it hosts Codex/Claude (ruled out) and runs agents with full access and no approval policy.

### Phase 3 — Vector data: bundle the store, verify the retrieval — UNCHANGED
Bundle Qdrant (or pgvector); retrieval probes (`dyno doctor --rag`); grades the retrieval path separately. Entry: Phase 2 shipped. Exit: a RAG setup whose retrieval grade is measured and printed, not assumed.

### Phase 4 — Fine-tuning: verification-first, Google connector — REWRITTEN (Section 3)
`dyno tune` submits a Google managed tuning job (SFT or distillation), fetches safetensors from Cloud Storage, converts to GGUF, runs `doctor --before/--after`. Local path (Unsloth / Axolotl) under the same interface. No trainer built. Entry: exam stable + replayable grade artifact. Exit: a distilled student that lost tool-calling is caught before any agent is wired to it.

### Phase 5 — Frameworks: verify the agent, not just the model — EXTENDED
`dyno verify` runs the probes through a LangChain / LlamaIndex agent pointed at the verified server. **New:** parameterized probe packs (custom tool sets, domain tasks, configurable thresholds — Section 2.4) ship here, designed in Phase 0. Tier 1–3 additions landing here: safety probes, MCP exam, small-model task packs, handoff verification, skills verification (Section 6). Entry: Phase 1 shipped. Exit: a LangChain agent that passes `dyno verify` and one that fails, with the failure traced to a specific probe.

### Phase 6 — The suite as a product (optional, last) — DASHBOARD PULLED FORWARD
- `dyno stack` and `dyno stack status` as in v1.
- **Dashboard as home (Section 4, if approved):** the dashboard becomes the first-class surface for stack status, exam history, certificates, and the connect UI — pulled forward from this phase into Phase 0/1 work, rather than arriving last.
- Services angle unchanged: Eclectic LLC installs and verifies stacks for small-business customers.
- Continuous verification (`dyno watch`) and the community grades registry land here (Section 6) — watch starts once the artifact exists, registry last.
- Entry: Phases 1–3 shipped and dogfooded on at least three machines. Non-goal unchanged: no hosted/cloud inference version.

## 6. 2027 additions — sequenced across tiers (Dec 11, 2026)

Sources: LangChain 2027 State of Agent Engineering (1,106 teams surveyed Nov–Dec 2026); Gartner via 2027 roundups; protocol consolidation (MCP 97M monthly SDK downloads, A2A v1.0 Mar 2026 with 150+ supporting orgs, ACP merged into A2A Aug 2025, both under Linux Foundation governance); small-model trend (Gartner: small task-specific models used 3x more than general-purpose LLMs by 2027).

The tiers are a stack, not parallel tracks.
- **Tier 1 — can we trust the grade** (foundation).
- **Tier 2 — what does the grade cover** (extends Tier 1).
- **Tier 3 — where does the grade go** (extends Tier 2).

Dependency rules:
- Every grade depends on eval rigor (methodology + variance). No new grade type ships before rigor lands.
- Everything that re-runs or compares grades depends on the replayable artifact (Phase 0).
- Task packs and skills verification depend on parameterized probe packs (Phase 0 design).
- Handoff verification builds on the MCP exam.
- The registry is last: grades must be comparable before they are aggregated.
- Parallel tracks: cost reporting and air-gapped mode can run alongside Tier 1.

### Sequence 1 — Tier 1: trust the grade (Phase 0)
- **Eval rigor.** Publish the probe methodology; report variance (run doctor 3x, show the spread); disclose what the exam cannot prove. Lands in Phase 0. Blocks: handoff grades, the registry.
- **Safety probes.** Injection-resistance probe: a malicious instruction inside a tool result — the Captured but Unseen case. Does the model follow it? Lands in Phase 0/5 with probe packs. Depends on: probe-pack design.
- **Exam through MCP.** Grade a model driving MCP tools, not just inline JSON. MCP is the tool layer in 2027; agents call tools through MCP servers. Lands in Phase 5 (verify), design in Phase 0. Depends on: probe-pack design, MCP client in the harness.
- **Continuous verification (`dyno watch`).** Re-run doctor on a schedule or on every model/prompt change; grade history; regression alerts. (LangChain 2027: only 31% of teams use production data to catch regressions; 12% are confident they can spot a quality drop.) Lands in Phase 6 as a feature, starts once the replayable artifact exists, grows as probes grow. Depends on: replayable artifact. This is Continuous Alignment (Day 30) as a product feature.

### Sequence 2 — Tier 2: what the grade covers (Phases 0/1/5)
- **Cost as a grade dimension.** Cost-per-task alongside the grade; the switcher ranks by cost-adjusted value. (Only 26% of orgs have full real-time visibility into AI costs.) Lands in Phase 1, extending usage logging. Parallel track — can run alongside Tier 1.
- **Delegated identity in the certificate.** Identity chain in the grade artifact: which model, which agent, who authorized it, scoped permissions. Lands in Phase 0 (artifact field). Parallel track.
- **Small-model task packs.** Probe packs for classification, extraction, routing — the Gartner 3x workloads, where the 2027 volume is. Lands in Phase 5. Depends on: parameterized probe packs (Phase 0).
- **Multi-agent handoff verification.** Grade A2A handoffs: does agent B correctly use agent A's output, where does the chain break. (2027 is the year of agent teams; reliability compounds across handoffs.) Lands in Phase 5, after the MCP exam + rigor. Depends on: MCP exam (Tier 1), eval rigor (Tier 1). This is the Bounded Swarm verification story — a swarm is only as trustworthy as its handoffs.

### Sequence 3 — Tier 3: where the grade goes (Phases 0/1/5/6)
- **Air-gapped mode.** Provably no network calls, bundled catalog, no leaderboard fetch. Lands in Phase 0/1 (packaging). Parallel track — can run any time.
- **Agent Skills verification (`dyno verify --skill`).** Grade a model with a skill loaded. Lands in Phase 5. Depends on: task packs (Tier 2).
- **Community grades registry.** Users submit doctor grades; the repo becomes the source of truth for which small models actually drive tools. Lands in Phase 6, LAST. Depends on: eval rigor, standardized artifact, grades in the wild. This is the repo-growth engine: network effect, content, and credibility in one move.

### Build order (summary)
1. Phase 0: rigor + artifact + probe-pack design (+ delegated identity field). In parallel: cost (Phase 1) and air-gapped mode.
2. Phase 5: safety probes, MCP exam, task packs.
3. Phase 5/6: handoff verification, then skills verification.
4. Phase 6: `dyno watch` (starts early, grows with the probes), registry last.

### What not to add (guardrails)
Robotics evals, voice/multimodal agents, building a model. The "never reimplement" rule still governs.

## Decision gates and kill criteria (v1, plus two)
- If LiteLLM ships local-model verification, Phase 1 shrinks to fallback/routing only.
- If Open WebUI ships verification of its own, Phase 2 becomes pure bundling.
- If Jan adds an agentic exam, re-evaluate Phase 2's UI choice — the exam is still the moat.
- **New:** if Google ships an agentic tool-calling eval for tuned models, Phase 4's connector narrows to the export/convert/doctor loop — the eval itself is not rebuilt.
- **New:** if a phase's exit gate can't be met without reimplementing an incumbent's core, cut the phase (v1 rule, restated — it now also governs the dashboard: if the dashboard can only carry the suite by reimplementing an incumbent UI, it stays a thin view).
- If `dyno connect` as a connector cannot keep the `dyno setup` payoff (a working agent at the end), the removal proposal is rejected on its own terms — see Section 4.
- **New:** if a new grade type cannot meet the rigor bar (published methodology + variance), it does not ship.

## Risks (from THESIS.md, carried forward — unchanged)
- R1: Anthropic's position on Claude Code + non-Anthropic backends still unanswered (#5577). Mitigation: Goose and Cline are fully-open first-class targets; the suite doesn't depend on Claude Code.
- R2: Small local models are genuinely weaker than frontier models. Mitigation: honesty is the brand — grades and tok/s, never Claude-quality promises.
- R3: Ollama or LM Studio could ship "fit" natively. Mitigation: the moat is the agent-bridge + guardrails + OSS trust, not fit math. If an incumbent ships a real tool-calling exam, the moat narrows to certificates + stack verification, and Phase 5 becomes the priority.

## What this means for the LinkedIn post
Nothing changes in the caption. It already says the accurate thing: AgentDyno lives in the evaluation layer and handles the run-it-locally part around it. Do not claim the suite — or the Google tuning loop — until Phase 2 / Phase 4 ship. The post's credibility comes from exactly this kind of restraint.

---

*V1 file preserved untouched at `agentdyno-suite-roadmap.md`. V2 is the adopted working roadmap: it folds in the critique and the Google connector Paul asked for, and records the sparring positions as open decisions for his call. (Filename keeps `-v2-draft` for link stability; the document itself is adopted, not a draft.)*
