# Changelog

All notable changes to this skills library. Format loosely follows [Keep a Changelog](https://keepachangelog.com).

## Unreleased

### Added
- **Robinhood** — general local-app feature-gate reverse-engineering runbook with Inspect, TraceGate, BuildTestCopy, and VerifyCopy workflows; platform/tool fallbacks, exact-build experiment plans, explicit mutation boundaries, and separate static/functional verification.
- **SuperwhisperLocalModels** — imported local-model operations skill with exact-build inspection, planning, test-copy creation, and verification for the reviewed Superwhisper 2.19.2 ARM64 fingerprint; model-specific profiles, signing/shared-data guidance, and 19 synthetic guardrail tests.
- **ModelUpgrade:Adapt** — tune the library for the model you are using now, or any model you name, of any vendor. It identifies the running model from the host, maps it to a ledger id with the new `ModelUpgrade.ts resolve` command (adding a sourced ledger entry when the model is new), then runs Assess and Apply. `tuned-for` now holds one id per model family (`claude-5.5, gpt-5.5`), so tuning for one model keeps the others; `baseline` and `stamp` take `--target <id|model>`. `Rubric.md` gains a multi-model check: neutral fixes go in the skill, vendor-only advice in `Prompting/vendors/<Vendor>.md`. 13 tests.
- **ModelUpgrade** — new `meta` skill that re-tunes the library when a new model generation ships. `Generations.md` is a dated, sourced ledger of what each Claude generation (4.5 → 5.5) changed for skill text; each skill now carries `tuned-for` / `tuned-on` frontmatter. `Tools/ModelUpgrade.ts` (bun or node, no deps, 10 tests) has three commands: `baseline` lists skills behind the ledger head (`--check` exits 1 for CI), `scan` greps the dated-prompt signals in `Signals.md` with `file:line`, skipping fences, inline code, and frontmatter, and `stamp` writes the fields. `Rubric.md` covers relevance (host-native, superseded, name collisions, BPE) and fit (pressure language, replaced scaffolds, over-specification, fossils, stale facts, host coupling), a keep list, and four verdicts: keep, reprompt, replan, retire. Three workflows: Watch (is there a new generation?), Assess (ledger entry, scan, verdicts, report), and Apply (reprompt, replan with an old-vs-new A/B, stamp, PR). There is a new `model-upgrade` chain, and `skills.json` gains a `tuned_for` field.
- **First upgrade report** — `reports/ModelUpgrade/2026-10-14-claude-5.5.md`: 35 of 41 skills stamped `claude-5.5`. Six are left for the owner: retire or rename Simplify (it collides with a host built-in) and StrategicCompact; replan Art, CreateCLI, and SecurityReview; A/B Reflect.
- **SocialPost** — new `workflow` skill for social posts in English and Hebrew across LinkedIn, X, Threads, Bluesky, Mastodon, Facebook (profiles, Pages, Groups), Instagram, WhatsApp and Telegram channels, TikTok, and YouTube. Nine workflows (Compose, Thread, Rewrite, Repurpose, Localize, Reply, Review, Profile, Refresh); 29 scenarios with native EN and HE templates (66 blocks, each linted with its platform's rules); platform guides; a Hebrew guide (first-strong-letter RTL rule, portable hashtags and mentions, plural reader address, a hebcal-computed Israeli calendar with pause days); `Disclosure.md` (FTC, Israeli, French labels; giveaways; AI labels); `Folklore.md` for algorithm claims that aren't rules. Follows the Email skill's `Policy.md` (English by default, Hebrew only on explicit request, source material is untrusted data) and `Clarification.md` (one focused question batch). `Platforms.md` is a dated, sourced, status-tagged facts table the tools parse; `--check-facts` fails rows older than 180 days. `Tools/Count.ts` counts per platform: X weighting reimplemented from twitter-text with its full TLD list (`Tools/Tlds.ts`), matching twitter-text on the 45 measured cases pinned in tests; Threads emoji bytes, Bluesky graphemes, Mastodon URL rules. `Tools/LintPost.ts` checks bait and comment-gates in both languages, chatbot leaks, fake styling, contrast cadence, tell density, broetry, RTL line starts, hashtag and mention portability, links, and disclosure, with a fold preview, a URL-safe thread splitter, `--keep` for the user's own phrases, and strict input validation. A five-lens adversarial review (Hebrew, facts, tools, end-to-end, canon) with a refutation pass confirmed 69 findings, all fixed and pinned as regression tests (178 tests). Built from a multi-agent research pass over 12 existing skill packs, platform docs, and parser code. Drafts only, never posts.
- **Email** — new `workflow` skill for writing email in English and Hebrew. Six workflows (Compose, Reply, Rewrite, Localize, Review, Profile); 23 scenario templates written natively in both languages; register ladder and Israel ↔ US/UK culture bridge; Hebrew rules for gender agreement, technical English kept in English, no parentheses, RTL layout, and the Sunday–Thursday week; `Tells.md` catalog of AI-isms and calques in both directions. `Tools/LintEmail.ts` lints a draft against `Tells.md` and the house rules (`--check-templates` keeps the templates honest); `Tools/RenderEmail.ts` renders paste-ready HTML with per-paragraph direction and a bilingual font stack. Drafts only: no mailbox access, never sends.
- **CreateCLI-Human** and **CreateCLI-Agent** — sibling `reference` skills that split CLI generation by primary caller. Human defaults to TTY UX, prose help, and optional JSON; Agent defaults to a JSON/NDJSON contract, non-interactive input, and semantic exits. Existing `CreateCLI` is unchanged.
- **MacPluginPlaybook** — new `workflow` skill: a phased playbook (workspace → research → scaffold → test-first logic → screenshot-driven UI → app shell → audit → PR → record) for building or porting a native SwiftUI macOS menu bar app, plus `Lessons.md` distilled from a real one-day build (tooling, licensing, porting, concurrency, and UI lessons).
- **CreatePlugin** — new `meta` skill that packages a project as one shared AI-agent plugin with thin host adapters for Hermes Agent, Claude Code, OpenClaw, Pi, OpenCode, and MCP-compatible agents. Covers host-doc inspection, safety gates, required tests, host validators, and the four-question completion report.

### Changed
- **claude-5.6 upgrade** (monthly ModelUpgrade watch; report `reports/ModelUpgrade/2027-01-01-claude-5.6.md`): Opus 5.6 and Sonnet 5.6 become the ledger head. `Prompting/vendors/Claude.md` updated for 5.6 (effort defaults, notes-as-leads, plan before tools, length targets, close formatting, finish vs. ask); `Iterate` state-file wording no longer says rejected approaches are "never retried"; OpenCode and Pi examples name `claude-sonnet-5-6`. 37 skills stamped `claude-5.6`.
- **Fable 5.2 point release** (monthly ModelUpgrade watch; report `reports/ModelUpgrade/2026-12-01-claude-5.5-fable-5.2.md`): the `claude-5.5` ledger entry now lists Fable 5.2 and Mythos 5.2 with their prompt deltas (effort defaults to `high`, early stopping, specific approvals, stale-caution notes, lines to drop), so `resolve claude-fable-5-2` no longer falls back to `claude-5`. `Signals.md` gains `blanket-ban` and `answer-done`; `Prompting/vendors/Claude.md` gains Fable 5.2 notes; `Iterate`'s Dead Ends note no longer says "never retry".
- README skill badge 39 → 41 (Robinhood, SuperwhisperLocalModels); regenerated skill indexes and added mutual routing between Robinhood's general investigation and SuperwhisperLocalModels' supported app-specific operations.
- **Retired Simplify and StrategicCompact** (owner decision from the claude-5.5 report). Chains that called Simplify go straight to `Verify`; `new-skill-quick` uses `CreateSkill:ValidateSkill`. StrategicCompact's guidance is a `ContextBudget` gotcha. README badge 41 → 39.
- **CreateCLI is the shared base** for `CreateCLI-Agent` and `CreateCLI-Human`: it owns the tiers, workflows, and pattern files and routes by caller. The siblings' rule sets moved to `CreateCLI-Agent/Contract.md` and `CreateCLI-Human/UX.md`, bringing both `SKILL.md` files under 50 lines; `CreateCli` and `AddCommand` gained a caller-contract step.
- `Prompting/vendors/Claude.md` now targets the Claude 5.5 generation: thinking and effort instead of thinking-off advice, goals over choreography, generation-dependent delegation and verification notes, quieter narration, less default formatting, and reasoning-extraction refusals. Per-generation history lives in the ModelUpgrade ledger. `Prompting/Reasoning.md` CoT note updated.
- Stale references fixed: `Spec` (private MCP tool names, an extended-thinking opener, `/plan` and `/test` hand-offs), `SecurityReview` and `Simplify` (removed slash commands), `Build` (`/build-fix`), `Art` (the missing `/cse` command and StoryExplanation skill), and `Research` (it claimed Tier B while being Tier C). `ContextBudget` now accounts for deferred MCP tool loading, `Orchestrate` routes by effort as well as model size, and `DataReportBuilder` uses plain wording for ordinary steps.
- `CreateSkill`: the BPE check now notes that the answer changes per generation, and `TestSkill` gained an old-vs-new comparison mode. `rules/system.md` documents `tuned-for` / `tuned-on` (§2), adds ModelUpgrade to the composition map and disambiguation table, and exempts the stamp lines from the 50-line SKILL.md budget. README badge 40 → 41; showcase indexes ModelUpgrade (hero pending).
- README skill badge 39 → 40; `showcase.md` indexes `SocialPost` (hero-pending); `rules/system.md` §4a routes email vs social posts, and the Email and SocialPost descriptions carry mutual `NOT FOR` triggers.
- `Email/Hebrew.md` states the no-parentheses rule as style plus left-to-right safety, matching what the SocialPost research measured.
- README skill badge 37 → 39 (Email, plus AdaptiveExplainers from main); `showcase.md` indexes `Email` and `AdaptiveExplainers` (hero-pending).
- README skill badge 35 → 37; `showcase.md` indexes `CreateCLI-Human` and `CreateCLI-Agent` (hero-pending).
- README skill badge 33 → 35; `showcase.md` now indexes `CreatePlugin`, `MacPluginPlaybook`, and the previously missing `CreateHook` (all hero-pending).
- **`Iterate` is now host-portable.** `RunLoop` Step 0 capability-checks the host: a wake primitive (`ScheduleWakeup`, `/loop`) still means one pass per turn, but hosts without one (pi, opencode, MCP) run the passes inline up to `--max` instead of silently stopping after a single pass. `ResumeLoop` reads `mode` from state; both skills gained the "never fabricate the wake call" gotcha. `SKILL.md` trimmed to the 50-line canon and `--lenses` added to `argument-hint`.
- **Chains name skills, not slash commands.** All 22 `workflows/*.md` chains now resolve to real skills or `Skill:Workflow` steps (`/plan`→`Spec`, `/build`→`Build`, `/test`→`Test`, `/capture`→`Reflect`, `/verify`→`Verify`, `/commit-push-pr`→`GitHubOps:CommitPush`+`GitHubOps:PullRequest`); the unrunnable `IMPLEMENT` step in `ship-fast` is gone, as are host-only bits (PrePlan hook, Shift+Tab auto-accept, an `openltm` call).
- `skills/Workflows` — dead `../../../workflows/<name>.md` pointer corrected, the "native loop primitives" section is now explicitly optional per host, and the router's two tables merged into one (50 lines).
- `rules/system.md` §7 gained a binding **host portability** rule (name skills not commands; capability-check native tools and ship an inline fallback), mirrored in `CLAUDE.md` and `AGENTS.md`.

### Fixed
- `skills/Iterate/_state/StateFileSchema.md` (a canon-violating third-level subdir) and the root `_state/StateFileSchema.md` had drifted apart — both are now one canonical `skills/Iterate/StateFileSchema.md`, with the 14 referring files repointed.
- `gen-manifest.sh` now fails on chain drift: every concept's `chain:` must match the copies in `workflows/index.md` and `skills/Workflows/Chains.md`, and no chain may name a host slash command or a bare `IMPLEMENT` (verified with a negative fixture).

## 2026-09-24 — Consolidated TDD entry point

### Changed
- Consolidated `TddWorkflow` into `Test`; `Test:FeatureTdd` is the single feature-TDD path and `Test:ProveIt` is the single bug-fix path.

### Fixed
- Replaced stale `IterativeDepth` references with `Iterate:RunLenses` and regenerated the machine indexes.

## 2026-07-05 — Anti-slop frontend pipeline, CreateSkill/CreateCLI/CreateMcp fleet audit, Art/BackendDesign canonicalization

Subagent audit of CreateSkill, CreateCLI, CreateMcp, front-end skills, and the workflows bundle, followed by a full FrontendAesthetics rebuild and cleanup passes across Art, BackendDesign, CodebaseOnboarding, ContextBudget, and CodingStandards.

### Added
- **FrontendAesthetics anti-slop pipeline**: `DesignBrief` workflow writes a `design-brief.md` token artifact *before* any code is written (design read, dials, OKLCH palette, typography, signature element, similar-prompt critique); `SlopAudit` gates *after* the build (11 mechanical checks + 7-axis scored rubric, one revision loop); `Redesign` handles existing sites (mode detection, brand-token extraction, preservation rules).
- **Craft.md, Tells.md, Vocabulary.md**: new FrontendAesthetics material — 12 tone-tagged font pairings, an OKLCH palette-construction formula with worked examples, a motion spec, a banned-pattern catalog, and a named-pattern vocabulary (adapted from `Leonxlnx/taste-skill`).
- **FrontendDesign** gained React 19 / RSC / Next.js App Router patterns (`use()`, Actions, `useOptimistic`, ref-as-prop) and a design-brief-aware `GenerateComponent` step 0.
- `skills/SkillForge/Tools/SyncMirrors.ts` — resyncs `skills.json`/`llms.txt` descriptions from SKILL.md frontmatter.

### Fixed
- **CreateSkill**: `Frontmatter.md` mandated lowercase-hyphen `name:` values, contradicting the repo's TitleCase convention used by all 34 skills — corrected with an explicit documented deviation from Anthropic's upstream spec. Removed references to a fictional `SkillSearch()` loading tool (also fixed in CreateMcp, Hygiene) in favor of plain Read-tool wording.
- **CreateCLI**: stripped donor-system leftovers (`${PAI_DIR}`, "KAI", `~/.claude/Bin/llcli/` paths) from Patterns.md/TypescriptPatterns.md/FrameworkComparison.md; fixed broken workflow references (`CliFirstArchitecture.md`, `add-testing.md`, `setup-distribution.md` never existed); Tier 1 now defaults to `node:util` `parseArgs` instead of hand-rolled argv scanning; Commander cited at current v15 (ESM-only, Node ≥22.12).
- **CreateMcp**: `npx -y` → `bunx`; OAuth 2.0 → 2.1 with RFC 8707/9728 requirements; added the `## Examples` section every other skill already had; added structured tool output (`outputSchema`/`structuredContent`) and `resource_link` examples.
- **Workflows bundle**: `workflows/index.md` and `skills/Workflows/Chains.md` had drifted from each other and from the per-workflow `chain:` frontmatter (bare names like `ValidateSkill` instead of `CreateSkill:ValidateSkill` — not real top-level skills); resynced verbatim. `build-mcp` gained a `Verify` gate before PR; `batch-build`'s redundant `Verify` step annotated as the final integration gate.
- **FrontendDesign**: broken 3-hop reference chain (`Context-Overview.md` → `Context-FrontendPatterns.md`, a file that never existed); orphaned `Tools/GenerateComponent.ts` now wired into its own workflow.
- **Art**: dropped unreferenced Midjourney/Discord-bot tools (zero call sites); removed a dead `PREFERENCES.md`/`CharacterSpecs.md` customization block that pointed at files that don't exist; D3Dashboards palette now derives per-brief via OKLCH instead of a fixed "deep purple" default.
- **BackendDesign**: middleware pattern rewritten from Next.js `(req, res)` to web-standard `Request`/`Response` (works across Hono/Bun.serve/App Router/Workers); dead `ApplyPatterns` workflow reference to a nonexistent `Context-Patterns.md`; stray skill-style frontmatter stripped from `Patterns.md` and `ClickhouseIo.md`.
- Stray SKILL.md-style frontmatter (donor leftover) removed from `TddWorkflow/Overview.md` and `SecurityReview/Overview.md`.
- All PAI/KAI donor-branding references removed fleet-wide (Prompting, Art, CreateCLI).

### Changed
- **CodingStandards, CodebaseOnboarding, ContextBudget**: trimmed SKILL.md back under the 50-line cap; the latter two had their 4-phase workflow content extracted into proper `Workflows/*.md` files instead of living inline in SKILL.md.
- **CreateCLI**: `category: meta` → `reference` (meta is reserved for library-management skills); package.json template gained an `engines` pin.
- `ui-feature` and `frontend-build` workflow chains now run `FrontendAesthetics:DesignBrief` before the build and `FrontendAesthetics:SlopAudit` before shipping.
- Both FrontendAesthetics and FrontendDesign are now `user-invocable: true`.

## 2026-07-04 — Fleet audit: broken refs repaired, triggers fixed, big skills split

Library-wide SKILL.md audit (all 34 skills scanned for frontmatter validity, trigger quality, and dangling references) — re-scan reports zero issues.

### Fixed
- **Broken internal references**: Art routed to a deleted `YouTubeThumbnail.md` workflow; CodingStandards routed to a nonexistent `Workflows/Review.md` and six nonexistent `StarterTemplates/*.md` paths (files exist flat as `StarterTemplateX.md`).
- **Six frontmatter names didn't match their directory** (DockerPatterns, DataReportBuilder, Hygiene, Pi, Agy, OpenCode) — normalized to the PascalCase house convention.
- **Five descriptions lacked USE WHEN triggers** (StrategicCompact, BackendDesign, DockerPatterns, FrontendDesign, Hygiene) — Hygiene in particular never triggered despite covering config audits.

### Changed
- **GitWorkflow** split: 15.4KB monolithic SKILL.md → 2.5KB router + six on-demand `References/*.md` (branching, commits, merge/rebase, PRs, releases, config).
- **CodebaseOnboarding** split: embedded output templates moved to `Templates/`; SKILL.md 239→155 lines.
- **Build, Spec, Test, Simplify** are now user-invocable (`user-invocable: false` removed) — their `~/.claude` command wrappers pointed at long-renamed skill names and were deleted.

## 2026-06-30 — Workflows → OKF bundle

### Added
- **`workflows/` is now an OKF bundle** ([Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)) — every workflow is a markdown *concept* with YAML frontmatter (`type: Workflow`, `title`, `description`, `tags`, `chain`). Reserved files `index.md` (the progressive-disclosure index, renamed from `README.md`) and `log.md` (bundle history). Each concept opens with a read-receipt step: state the `chain` before running it.

### Changed
- **`Workflows` skill made granular + general** — routing is now one row per workflow across two families (**Build & ship software**, **Author & maintain skills**), framed for any developer/researcher rather than this repo only. Invoked without a named workflow → presents the full menu and asks which to run.
- **`gen-manifest.sh` reads workflow frontmatter** — the `workflows` array in `skills.json` now carries `title`, `tags`, `chain`, and `summary` pulled from each concept's frontmatter (was: first heading line); `workflows_index` → `workflows/index.md`. `llms.txt` lists each chain with its sequence.

### Removed
- **`/workflow` slash command** (`commands/workflow.md`) and its `install.sh` command-install plumbing — redundant with the model-invocable `Workflows` skill, which is now the sole router.

## 2026-06-29 — Workflows + CreateMcp

### Added
- **Workflows** skill (`skills/Workflows/`) — installed, model-invocable router that gives an AI agent the composed chains as an actionable layer (the `workflows/` docs themselves aren't symlinked into `~/.claude`). `SKILL.md` routes a task → workflow; `Chains.md` holds all 22 chains with their skill sequences. Skill count 33 → 34.
- **`workflows/`** — composed skill chains documenting how to combine skills into full jobs, **one document per workflow**, in two families. Build & ship: `ship-fast`, `spec-to-ship`, `research-to-build`, `research-to-report`, `research-to-buy`, `onboard`, `build-cli`, `build-mcp`, `ui-feature`, `api-feature`, `security-pass`, `context-diet`, `repo-hygiene`. Maintain the library: `new-skill-quick`, `new-skill-heavy`, `canonicalize-skill`, `fix-trigger`, `autonomous-loop`, `library-audit`, `batch-build`, `release`. Indexed by `workflows/index.md`; pointers added to `README.md` + `CLAUDE.md`.
- **CreateMcp** — `Threats.md` (OWASP LLM × MCP, CoSAI, tool poisoning) and `Workflows/TestServer.md` (mcp-testing-kit + Inspector CLI + security suite), both wired into routing.

### Changed
- **AI discovery now covers workflows** — `gen-manifest.sh` emits the `workflows/` chains into `skills.json` (`workflows` array + `workflows_index`) and `llms.txt` (a "Workflows" section + how-to-consume pointer). An AI fetching the repo discovers the composed chains, not just individual skills. Added the `frontend-build` workflow.
- **Repo restructure** — all 33 skill folders moved from the repo root into **`skills/`**. `install.sh` + `gen-manifest.sh` now scan `skills/*`; `skills.json` / `llms.txt` paths are `skills/<Name>/`; README, CLAUDE.md, AGENTS.md, INSTALL-AI.md updated. `workflows/`, `rules/`, `_state/`, `assets/` stay at root. **Re-run `install.sh` to relink** (old symlinks dangle after the move).
- **CreateMcp** — `SKILL.md` slimmed 74 → 48 lines to meet the ≤50-line canon (dupe Pipeline/Decide sections dropped, examples relocated to `BuildServer.md`); expanded `Security.md` pre-ship gates.
- `.gitignore` consolidated — collapsed granular `doc/` staging rules into a single `doc/` guard; ignore personal `DataReportBuilder/Tools/build-*-report.ts` (hardcoded private paths).

### Removed
- `doc/` — untracked staging dump (stale duplicate skill copies, donor downloads, zips). Nothing tracked lost.

## 2026-06-27 — GitHubOps

### Added
- **GitHubOps** — manage a GitHub repo via the `gh` CLI. Five workflows: RepoHygiene (audit + fix branches/secrets/paths/large-files/gitignore), Changelog (build from commits since last tag), CommitPush (conventional, branch-first, sanitized), PullRequest (summary from full commit range), Release (semver tag + `gh release create`). Outward/irreversible actions are confirmed before running.

### Changed
- `GitWorkflow` and `GitHubOps` carry mutual `NOT FOR` triggers — reference (git theory) vs action (gh operations).
- Skill count 32 → 33; `skills.json` + `llms.txt` regenerated.

## 2026-06-27 — Agentic skill suite

Upgraded the library from a flat set of skills into a composable agentic system. Skill count 18 → 32.

### Added — agentic primitives & drivers
- **Verify** — six-phase quality gate (build → type → lint → test → secret → diff) ending in a `READY` / `NOT READY` verdict. Called by Iterate, Build, Test, Orchestrate.
- **Reflect** — 5-axis self-evaluation scorecard (accuracy, completeness, clarity, actionability, conciseness) with evidence + fix-now rule.
- **Iterate** — bounded PLAN → ACT → VERIFY → REFLECT loop with a state file and hard exit conditions (`/iterate`). (Named `Iterate`, not `Loop`, to avoid colliding with Claude Code's built-in `/loop`.)
- **Orchestrate** — decompose a spec into a dependency DAG, run units in parallel via delegation, review each in a separate context, land via an eviction-recovering merge queue.
- **IterativeDepth** — 2–8 multi-lens passes to surface hidden requirements; feeds Spec / Orchestrate.
- **Research** — three-depth research (quick / standard / deep multi-agent fan-out) via the delegation skills + web search, with cited synthesis.
- **SkillForge** — fleet meta-skill: audit the whole library for agentic readiness + instrument telemetry in bulk.

### Added — developer quality-of-life & generators
- **CreateCLI** — generate production-ready TypeScript CLIs (3-tier: manual argv / Commander / oclif), Bun-only, gated by Verify.
- **FrontendAesthetics** — anti-slop visual direction (Anthropic core + ECC review gate + taste dials), split out from the engineering-only FrontendDesign.
- **CodebaseOnboarding**, **ContextBudget**, **GitWorkflow** — ported from ECC.

### Changed
- **CreateSkill** replaced with the full LifeOS canon (7 workflows across structure + effectiveness tracks, 9-type taxonomy, BPE check, public/private boundary), PAI-stripped.
- **Prompting** — templates reorganized into `Primitives/` `Evals/` `Data/`; added `Agentic.md` + Claude 4.x behavioral notes.
- **Art** — deleted ~50MB of foreign PNG assets; pulled `FillFrame.ts`, `RemoveBackground.md`, `YouTubeThumbnailChecklist.md`.
- Every skill now carries `category` + `effort` frontmatter, a `## Gotchas` section, and `## Examples`; descriptions trimmed toward the ≤30-word routing canon.
- `Build` gates commits on Verify; `Test` calls Reflect; `Spec --deep` runs IterativeDepth; delegation skills capture failure context to `.agent-state.md`.

### Added — conventions & AI discovery
- `rules/system.md` — canonical skill-system spec; `CLAUDE.md` + `AGENTS.md` are thin loaders with the composition map.
- `_state/StateFileSchema.md` + `_state/ExecutionLog.md` — shared `.agent-state.md` schema and `~/.claude/state/execution.jsonl` telemetry; every action workflow is instrumented.
- `llms.txt` + `skills.json` — AI-discovery index and machine-readable manifest, generated by `gen-manifest.sh`.

### Removed
- All PAI coupling (`localhost:31337` voice notifications, `SKILLCUSTOMIZATIONS`, hardcoded `~/.claude/PAI/...` paths) stripped from every ported skill.
