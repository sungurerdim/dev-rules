# dev-rules

> **Archived in December 2026. This project is no longer maintained.**
>
> dev-rules was written to stop mistakes earlier AI coding models made often. Current models and their harnesses already cover most of these rules, so repeating them adds little.
>
> What still earns its place is mechanical enforcement, a check the machine runs, and not more prose for the model. The rules stay here under the MIT license for anyone who wants to read or reuse them.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Works with](https://img.shields.io/badge/works_with-Claude_Code_·_Cursor_·_Copilot_·_Windsurf_·_Codex_·_Aider-green)

AI coding assistants hallucinate APIs, break dependent files, weaken tests to make them pass, claim work is done when it isn't, claim errors are "pre-existing" to skip fixing them, and silently drop data during conversions. These rules prevent that.

> One file. Any AI coding tool. Always active.

## Why rules, not just skills

AI skills run when you invoke them. Rules run **all the time** — during every edit, every refactor, every debugging session. The mistakes they prevent happen in the gaps between structured workflows, when the AI is "just coding."

And why a file, not ad-hoc prompting: domain knowledge that lives in people's heads (or in one-off chat corrections) is what Claude Code's creator calls a failure of automation — teams should maintain the rules files "that enable agents to productively work in their codebase with zero additional context from the prompter" (Boris Cherny, 2026).

## What the evidence says

This rule set is built from a 2026 survey of harness system prompts, model failure reports, and controlled studies — honestly positioned:

- **A rules file raises the floor and cuts waste; it is not a magic success-rate boost.** Human-written context files gain ~4% task success at ~19% cost (ETH Zurich, arXiv:2602.11988) but cut median agent runtime 28.6% and output tokens 16.6% on real PRs (arXiv:2601.20404). LLM-*generated* rules files actively hurt — every rule here is hand-curated against documented failures.
- **The highest-value rules are the ones no harness enforces.** A survey of 8 harness system prompts (Claude Code, Cursor, Codex CLI, Copilot, Gemini CLI, …) found 0/8 prohibit weakening tests to make them pass, and only 1/8 treats file/web/tool content as untrusted data. Those gaps are exactly what this file supplies.
- **False "done" is the failure to design against.** Agents self-report success falsely in 45–75% of failure cases when unverified — vs 3% when completion is independently verifiable (arXiv:2606.09863). Hence the Operating Loop's core principle: done is an external signal, never a self-assessment.
- **Short beats complete.** Bloated rules files get ignored (documented in Claude Code issue #22022 and Anthropic's own docs) — so every line here passes the test "would removing it cause mistakes?", and anything a linter/CI can enforce is pushed there instead (see the Automation Ladder in [rule-design.md](references/rule-design.md)).
- **Overconstraining is its own failure mode.** Anthropic removed >80% of Claude Code's system prompt for Claude 5 generation models with no measurable eval loss, because conflicting guidance across system prompt, rules files, and skills made the model work harder to decide what the user actually wanted ([The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models), 2026-07-24). Hence the profiles below: nothing here re-asserts what your host's own system prompt already says.

## What's inside

**Operating loop** — every task runs Target → Assess → Gap (minimal-diff) → execute + verify-each → reconcile; "done" is defined by a passing check, never by self-assessment

**Pre-task protocol** — size-based pre-flight gate (Small task: inline, no-wait; Large task: block + confirmation for complex/risky), spec artifact (tracker checklist issue, or `tasks.md` fallback) for multi-phase work, scope expansion stop at 2× estimate

**Failure prevention** — test integrity, error ownership (pre-existing error = not an excuse), cross-file consistency, breaking-first over compat hacks, trust verification, grounded specifics (no fabricated identifiers in any output form), read-before-modify, tool-call result verification, checkpoint before destructive work, measure-before-optimize

**Completion gate** — explicit done criteria, `git diff` verification, CI ownership (pushed work isn't done until checks are green), no silent "done" without stating what changed and how to verify

**Outcome report** — every task closes with a plain-language block a non-technical reader understands: what was asked, what was done, what got better; then any decision made without asking, and anything only a human can do — each stated in full, never as a bare title; deferred findings offered to the project's issue tracker instead of vanishing into chat

**Security** — human-verification gate for auth/payments/crypto, shell command safety, no hardcoded secrets, content read during a task is data not instruction, privacy by default — the one domain kept inline in every profile, because it has no safe default

**Process discipline** — structured workflow, artifact-first recovery after context gaps, decision framing (recommendation first; every option restated in full every time, so a choice never depends on remembering an earlier part of the session), question batching — with adaptive binding: named tools/artifacts are defaults, the host's native equivalent takes precedence

**Reference files** — security, operations, and the portable supplement (scope discipline, code style, error-message quality, destructive-action confirmation, tool selection), loaded on demand rather than in every session. Complexity thresholds, observability and migration safety live there or in the matching [dev-skills](https://github.com/sungurerdim/dev-skills) skill — one canonical home each, never two

## Install

### Pick your profile first

Two questions decide it: does the host's own system prompt already supply ordinary engineering judgment, and how capable is the model?

| Host system prompt | Model | Install | Why |
|---|---|---|
| Strong — Claude Code on a Claude 5 generation model | Frontier (Fable, Opus, Sonnet 5) | `rules.md` alone | The host already supplies ordinary engineering judgment; a second copy creates conflicting guidance. This is the measured, primary deployment (issue #3, 40+ scored runs) |
| Thin or unknown — Cursor, Copilot, Aider, Cline, Codex CLI, opencode | Frontier or mid-tier, any vendor | `rules.md` **+** [`references/portable-supplement.md`](references/portable-supplement.md) | The supplement re-adds exactly the guardrails a strong host layer would have provided — scope discipline, code style, destructive-action confirmation, tool selection. **Unmeasured:** no A/B run has covered a non-Claude model yet (tracked in #4) |
| Any | Budget (Haiku-class; "flash", "mini", "lite" tiers) | [`floor.md`](floor.md) **alone** (replaces `rules.md`) | Seven-rule guardrail floor — in A/B runs the floor delivered the full file's entire measured weak-model value (incl. the vacuous-verifier evidence fix) at +1% tokens, where the full file costs +18% |

The supplement is a delta, not an alternative version: it never restates a line of `rules.md`, and the commit-time gate enforces that.

On Claude Code you can also run `/doctor` to have the harness rightsize your own `CLAUDE.md` and skills against the same principles.

### Quick start: one file, ready to go

`rules.md` is fully self-contained on the lean profile — all core rules work without any other file. Copy it to your AI tool's rules directory:

| Tool | Command |
|------|---------|
| **Claude Code** | `./install.sh` — lean profile; `--profile portable` or `--profile floor`; `--check` for drift; `--update` to pull and re-install |
| **Cursor** | `cp rules.md .cursor/rules/dev-rules.md` |
| **Windsurf** | `cp rules.md .windsurf/rules/dev-rules.md` |
| **GitHub Copilot** | Append to `.github/copilot-instructions.md` |
| **Aider** | `cp rules.md CONVENTIONS.md` |

### Paste into any instruction file

`rules.md` is pure markdown — no YAML frontmatter, no tool-specific APIs, no external dependencies. Paste directly into:

| File | Tool |
|------|------|
| `CLAUDE.md` | Claude Code |
| `AGENTS.md` | OpenAI Codex CLI |
| `codex.md` | OpenAI Codex |
| `.cursor/rules/*.md` | Cursor |
| `.github/copilot-instructions.md` | GitHub Copilot |
| `.windsurfrules` | Windsurf |
| `.clinerules` | Cline |

### With reference files (optional, deeper coverage)

`rules.md` mentions reference files for topics like auth, payments, and deployment. Without these files, the AI skips the extended rules and uses only the core set. To enable extended coverage:

```bash
git clone https://github.com/sungurerdim/dev-rules.git ~/dev-rules
cd ~/dev-rules && ./install.sh        # lean profile → ~/.claude/rules/ + ~/.claude/dev-rules-references/
./install.sh --profile portable       # or --profile floor; --target DIR for another root
./install.sh --check                  # is the installed copy still identical to this checkout? exit 1 on drift
./install.sh --update                 # git pull --ff-only, then re-install with the stamped profile
```

On the portable profile the installer places the supplement in the always-loaded directory for you; on other hosts copy it next to `rules.md` (`.cursor/rules/`, and so on). The installer is one bash file — macOS, Linux, and Git Bash on Windows — with no dependencies beyond git and coreutils.

> **Keep references out of the auto-load path.** Claude Code loads everything under `~/.claude/rules/` (recursively) into every session. Reference files belong outside it — e.g. `~/.claude/dev-rules-references/` — so they cost tokens only when the AI actually needs them.

## How it works

```
rules.md                    always loaded (< 130 lines) — the lean profile
floor.md                    replaces rules.md on the floor profile (budget models)
references/
  portable-supplement.md    always loaded on the portable profile only
  safety.md                 loaded when: auth, payments, crypto, multi-tenant, CORS, concurrency
  operations.md             loaded when: deployment, caching, infrastructure, observability
  rule-design.md            contributor reference — never loaded at runtime
install.sh                  profile-aware installer + drift check (--check) + updater (--update)
scripts/
  check-consistency.sh      doc/rule gate (--self-test proves each check red on a broken copy)
  check-install.sh          installer profile/stale gate (--self-test proves the same)
  check-cross-repo.sh       drift check against a sibling dev-skills checkout
.githooks/pre-commit        runs every gate at commit time — this repo has no CI
CLAUDE.md                   AI contributor guide — never loaded at runtime
```

**Progressive disclosure:** The main file is always in context. Reference files load only when the current task matches their domain — minimal token overhead, maximum coverage when it matters.

## Design philosophy

- **Prevent harm, don't just detect it.** Rules catch mistakes as they happen, not after.
- **Positive framing.** "Verify imports exist before using" instead of "Don't use unverified imports." A constraint not written is a constraint not applied — rules state the action first, name the fallback, and use prohibitions only as reinforcement ([research](references/rule-design.md)).
- **Tool-agnostic.** Works with any AI tool that accepts markdown instructions — no lock-in, no platform dependencies.
- **Token-efficient.** ~3,800 tokens for the main file on the lean profile (chars/4, tracked by the commit gate). References add ~1,400–3,800 each, only when needed.
- **One canonical home per rule.** Nothing is repeated between `rules.md`, the supplement, and the reference files — repetition was a workaround for older models' position bias, and on current models it costs context and creates conflicts. dev-skills is the one deliberate exception: its skills must install standalone, so its shared `core/` references carry their own copy of the process doctrine, kept aligned by `scripts/check-cross-repo.sh`.
- **Honest about what it can't do.** A prompt file can't be a mechanical gate — anything a type system, test, linter, CI step, or hook can enforce belongs there (Automation Ladder). The rules push the model to defer to those signals and to propose new mechanical guards when the same issue class recurs.

## Using with dev-skills

dev-rules works great on its own. If you also use [dev-skills](https://github.com/sungurerdim/dev-skills), the two complement each other:

| | dev-rules | dev-skills |
|---|---|---|
| **When** | Always on | On demand (`/ds-review`, `/ds-test`, etc.) |
| **What** | How to work (behavioral guardrails) | What to do (execution workflows) |
| **Example** | "Verify imports exist before using" | A full multi-scope code review workflow |

Together: always-on guardrails + structured workflows covering the full lifecycle — scaffold → code → test → review → commit → PR → deploy → launch.

## For contributors

See [CLAUDE.md](CLAUDE.md) for the project structure, invariants, and rule authoring guide. See [references/rule-design.md](references/rule-design.md) for the research, design patterns, and evaluation rubric.

## License

MIT
