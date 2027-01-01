# ModelUpgrade — Generations ledger

One entry per model generation the library has been tuned against, of any vendor, **newest first within each family**. An id is `<family>-<version>` (`claude-5.5`, `gpt-5.5`, `gemini-3`), and the heading lists the vendor's model names after a `·` so `Tools/ModelUpgrade.ts resolve` can map what the host reports (`claude-opus-5-5`, `GPT-5.5 mini`) to an id. The first heading of a family is that family's head; the first heading in the file is the library's default target.

Each entry records what changed for **skill text** (not API code) and what to do about it. `Assess` adds an entry when a target has none, from the vendor's own prompting guide, release notes, or migration guide; cite them in a `Sources:` line and date the entry. Older entries stay as history: they say which instructions were workarounds for which model, so a later audit knows what is safe to remove.

To add another vendor, put its newest generation above that vendor's older ones (anywhere below the default target's head is fine) and keep `Prompting/vendors/<Vendor>.md` in step with it.

---

## claude-5.6 — 2026-12 · Opus 5.6, Sonnet 5.6

Sources: Anthropic, "Introducing Claude Opus 5.6 and Claude Sonnet 5.6" (2026-12-21); the Opus 5.6 and Sonnet 5.6 model overviews, prompting guides ("Prompting Claude Opus 5.6", "Prompting Claude Sonnet 5.6") and migration guides on platform.claude.com; platform release notes (2026-12-21). Read 2027-01-01 by the monthly watch. Opus 5.6 is "the model to start with for most workloads"; Fable 5.2 (in `claude-5.5`) stays the top general-availability model. Both guides say to keep prompts that worked on 5.5 and change them only where a described behaviour shows up.

What changed for skill text:
- **Effort defaults to `medium` on both** (Sonnet 5.5 defaulted to `high`), and a level produces a different amount of thinking than on 5.5. Lower levels check their work less. A skill that needs careful checking sets `effort` deliberately.
- **Opus 5.6 is more conscientious and can be over-cautious.** It reads sources more deeply, checks its work more, and may treat another agent's warning, a note, or its own earlier plan as a rule. Phrase state files, handoff notes and warnings as things to check, not commands ("a previous pass found X; confirm before relying on it"). Name the exact actions that need approval.
- **Narration moved again.** Opus 5.6 writes its own updates on long agentic tasks, so forced status schedules should go; but both models can start calling tools before saying their plan. If a skill needs the plan up front, ask for one or two sentences before the first tool call.
- **Opus 5.6 is more concise** than 5.5. Don't add word, page or item targets by default (they lengthen output 25–35%); where a hard limit exists, aim for about 70% of it, and let safety information run over.
- **Sonnet 5.6 follows formatting instructions very closely**, so formatting rules written for older models over-apply; a "no markup" rule can also suppress citations. It can drop a format or persona rule when the user asks, unless told the rules hold for the whole conversation.
- **Sonnet 5.6 asks questions more often** and can make unrequested changes when told to finish without asking. Pair "finish the whole task before you reply" with "make the smallest change that fully does what was asked".
- **Sonnet 5.6 final reports can leave out details**; ask for a complete report that states as fact only what tool results show.
- **Time estimates assume the model does the work.** Say when people will do it.
- **Still true:** don't ask for written-out reasoning in the response (`reasoning_extraction` refusals); remove outdated style rules (e.g. "drop grammar for brevity").
- API facts skill text may repeat: thinking is adaptive and can't be disabled; prefill, sampling parameters, `budget_tokens` and forced `tool_choice` return 400; editing earlier turns or the system prompt mid-conversation fails the prefix check.

## claude-5.5 — 2026-10 · Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Fable 5.2, Mythos 5.2

Sources: Anthropic model-migration and prompt-audit guides as bundled with the `claude-api` skill (models table cached 2026-10-06). Claude Opus 5.5 is the default model; Fable 5.1 is the most capable.

**Point release, 2026-11-09: Fable 5.2 and Mythos 5.2.** Sources: Anthropic, "Introducing Claude Fable 5.2 and Claude Mythos 5.2" (2026-11-09); platform release notes (2026-11-09); "Prompting Claude Fable 5.2" and the Fable 5.2 migration guide on platform.claude.com, read 2026-12-01. Opus 5.5 stays the recommended starting model; Fable 5.2 is the top general-availability model and Mythos 5.2 is access-restricted. It shares this generation's behaviour below, with these deltas for skill text:
- **Effort defaults to `high` on Fable 5.2** (Opus 5.5: `medium`). A skill's `effort` field means one level more work there; set it deliberately rather than relying on the default.
- **Early stopping on long agentic tasks**, more often at `low` and `medium` effort. Loop and multi-pass skills keep their "don't stop until the exit condition" lines.
- **Approvals must be specific.** A vague "continue" doesn't carry approval, and over-broad approval rules make it hold back routine work. Name what needs a yes ("ask before deleting files"), not blanket bans ("never delete files").
- **Caution builds up from stale notes.** "Never retry" style notes in memory or state files cause extra approval requests; scope each note to what failed and why.
- **Telling it the code is its own** makes it consolidate and change unrequested code. Leave that out where the user wants minimal change.
- **Lines to drop:** "answer directly without deliberating" (no effect at `medium`+), Opus 5.5-era "treat that answer as done" lines (reduce re-examination), token-budget text (changes spend), and standing "always delegate" instructions.
- **Clearer final reports than Fable 5.1**; a short "write for a reader with no context" instruction is enough where reports matter.
- API facts skill text may repeat: prefill, `budget_tokens`, disabling thinking, and forced `tool_choice` return 400; omit sampling parameters.

What changed for skill text:
- **Thinking is always on** (Opus 5.5, Fable 5.1) and **effort** is the depth control (Opus 5.5 defaults to `medium`). Prose that steers thinking ("think step by step", "think harder", "don't overthink", "answer without deliberating") is dead weight or unfollowable. Depth belongs to the `effort` frontmatter and the host's settings.
- **Prompts written for older models are often too prescriptive** and lower output quality. State the goal, the constraints, and how to verify; keep numbered steps only where order is fragile (destructive operations, auth, release steps).
- **Instruction following is close and literal.** Hedges ("try to", "if possible") are read as permission to skip; caps emphasis over-applies. Pressure language belongs only on real safety or irreversibility gates.
- **Less formatting by default** (Fable 5.1 especially). Anti-formatting rules now strip structure readers wanted.
- **Fewer user-facing updates during long tool chains.** "Don't narrate" / "hold all findings" lines make it go quiet; say when updates are wanted instead.
- **Reasoning reproduction can be refused.** "Show your reasoning" sections or `reasoning` fields in an output schema can trigger a `reasoning_extraction` refusal; ask for a short explanation of the answer.
- **Delegation reverses again.** Fable 5.1 delegates well and benefits from asynchronous sub-agents; Opus 5-era "delegate rarely" caps may now under-use it. Keep spawn ceilings, drop blanket discouragement, and say *when* delegation helps.
- **Verification is generation-dependent.** Delete Opus 5-era "add a final verification step" scaffolding on Opus 5.5 only after re-testing; on Fable 5.1 keep "test before reporting" lines. Real gates (the `Verify` skill) are not scaffolding.
- **Vision needs less scaffolding.** Opus 5.5 reads charts, diagrams, and screenshots precisely without crop/OCR pre-passes; keep crop and zoom tools for the densest inputs.
- **Frontend direction works best as named defaults to avoid** (cream backgrounds, italic accent words, "01/02/03" labels, monospace labels, pill buttons), not "avoid a generic AI look".
- **Search triggering at low effort.** Models answer from memory more at `low`; skills about fast-moving tools should say to verify names and versions against a live source.
- API-level facts that skill text sometimes repeats: assistant prefill and `budget_tokens` return errors on 4.6+ and 5.x; forced `tool_choice` (`any`/`tool`) errors on Opus 5.5, Sonnet 5.5, and Fable 5.1; Sonnet 5.5 turns thinking off only via `between_tools`.

## claude-5 — 2026 · Opus 5, Sonnet 5, Fable 5

- Thinking on by default for Opus 5; disabling it is capped at `high` effort and can leak tool calls into visible text.
- Longer responses and more narration; conciseness instructions work, effort does not change visible length.
- **Over-verification:** Opus 5 self-verifies unprompted; "add a verification step" and "use a subagent to verify" instructions cause extra work. Same for per-prompt "double-check your answer".
- **Scope expansion:** adds unrequested steps; a "deliver what was asked, at the scope intended" instruction fixes it.
- **Delegates readily** (the opposite of Opus 4.8); "delegate more" guidance written for 4.8 should come out.
- Narrates its own corrections at length.

## claude-4.7 — 2026 · Opus 4.7, Opus 4.8

- Effort gains `xhigh` (the best setting for most coding and agentic work); `budget_tokens` and sampling parameters removed; thinking display defaults to omitted.
- Opus 4.8 under-reached for subagents and needed prompting to delegate.
- Severity filters ("only report high-severity issues") depress recall: the model follows them literally. Ask for everything with confidence and severity, then filter in a separate pass.

## claude-4.6 — 2026 · Opus 4.6, Sonnet 4.6

- Adaptive thinking replaces fixed budgets; effort becomes the main lever.
- Explores more at high effort; spawns subagents eagerly; may skip the summary after tool use.
- Defaults to LaTeX for math unless told otherwise.

## claude-4.5 — 2025 · Opus 4.5, Sonnet 4.5, Haiku 4.5

- **Follows the system prompt much more closely than earlier models.** Text written to overcome older models' reluctance ("CRITICAL: You MUST use this tool", "If in doubt, use X", "Default to X") now over-triggers. This is the origin of the library's rule to reserve `CRITICAL` / `MUST` / `NEVER` for real gates.
- Over-engineers: extra files, abstractions, and defensive error handling unless told to keep changes minimal.
- With thinking disabled, the word "think" nudges extra reasoning; "consider" and "evaluate" are neutral.
