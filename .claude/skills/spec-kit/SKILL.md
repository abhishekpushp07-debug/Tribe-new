---
name: "spec-kit"
description: "Use before building any app or feature with a coding agent, fixing a real bug, or judging a startup idea: GitHub Spec Kit flow, constitution to converge, in Claude Code or by hand."
---

# Spec Kit: spec first, code second

Source: github.com/github/spec-kit (MIT), read 8 Dec 2026 at v1.4.9.dev0 (Spec Kit 1.x).
Core idea: write down **what** and **why** first, then **how**, then ordered tasks, then code, then check the code against the spec until nothing is missing.

## 0. Pick the process
| Need | Process | Ends with |
|---|---|---|
| Build an app or feature (jeelive features, new apps, Emergent builds) | Spec-Driven Development (core) | spec carried to working code, "Converged" |
| Something is broken | Bug extension | verdict `verified` / `partial` / `failed` (only `verified` = fixed) |
| Is this idea worth building? | Assess extension | `go` / `needs-clarification` / `kill` |

Fits with his other skills: grill-then-build's question rounds feed the clarify step; ship-safety-check runs before anything ships; lean-context throughout.

## 1. Mode A: Claude Code on his PC (real CLI)
Needs Python 3.11+, uv, git.
```
uv tool install specify-cli
specify init my-app --integration claude                 # new project
specify init --here --force --integration claude         # existing repo: commit a clean baseline first
specify check                                            # verify setup
specify self upgrade                                     # later upgrades (uv tool install does NOT upgrade)
```
- Skills land in `.claude/skills/speckit-<command>/SKILL.md`; run them in Claude's chat as `/speckit-specify` etc., one at a time, reviewing each result.
- **Default setup, decided for him (8 Dec 2026):** plain `specify init <app> --integration claude`, no extra options. This keeps Claude able to start Spec Kit steps by itself, which matters because he won't type slash commands. Only add `--integration-options="--no-model-invocation"` if Claude Code ever warns that the skill list is too long, and tell him in plain words first.
- Extensions: `specify extension add bug`, `specify extension add assess`. Presets: `lean` = minimal prompts and artifacts for small jobs. Catalog items are not audited: read their source (ship-safety-check) before installing.
- `specify mcp` is an experimental, read-only local MCP server (artifact inventory only), not needed for normal use.
- The cloud sandbox in claude.ai blocked installing the CLI (8 Dec 2026), so the CLI runs on his PC.

## 2. Mode B: by hand (claude.ai chat, Emergent, any agent)
Same steps and same rules, done manually: produce `constitution.md`, `spec.md`, `plan.md`, `tasks.md` as files or docs, one step per message, and wait for his OK between steps. For Emergent or another builder, hand over spec + plan + tasks as the build packet, with tasks in the exact format below.

## 3. The SDD steps and their rules
Run order: constitution (once per project) → specify → clarify* → plan → checklist* → tasks → analyze* → implement → converge, then repeat implement → converge until it reports **Converged**. (* = optional quality gates)

**constitution** → `.specify/memory/constitution.md`: the project's non-negotiable principles (quality, testing, security, simplicity). Versioned: MAJOR = principle removed or redefined, MINOR = principle added, PATCH = wording.

**specify** → `specs/<feature>/spec.md`: what and why only, no tech stack.
- User stories ranked P1, P2, P3; each one independently testable and shippable on its own.
- Edge cases; numbered functional requirements; key entities if data is involved.
- Success criteria: measurable and technology-agnostic ("a student finds a mock in under 10 s", not "Redis cache").
- Assumptions written down.
- At most **3** `[NEEDS CLARIFICATION: question]` markers; each asked with an A/B/C options table showing what each answer means. Everything else gets a reasonable default, recorded as an assumption.
- A requirements checklist must pass: no markers left, criteria measurable, no implementation details.

**clarify**: at most **5** questions in the whole session, asked one at a time, chosen by impact × uncertainty. Each is multiple choice (2-5 options) or a short answer of 5 words or fewer. Every answer is written back into the spec.

**plan** → `plan.md` + `research.md`, `data-model.md`, `contracts/`, `quickstart.md`: the how and the stack. A Constitution Check gate runs before and after design; any unjustified violation or open clarification stops the plan.

**checklist**: "unit tests for the requirements": checks whether requirements are complete, clear and testable, not whether code works. He ticks custom checklists himself.

**tasks** → `tasks.md`, phases: Setup → Foundational (blocks everything) → one phase per user story in priority order → Polish. MVP = User Story 1 alone. Every line exactly:
```
- [ ] T001 [P] [US1] Action with the exact file path
```
`[P]` only when it touches different files and depends on nothing unfinished; `[USn]` only inside story phases.

**analyze**: strictly read-only cross-check of spec, plan and tasks. Findings table with ID, category, severity (CRITICAL / HIGH / MEDIUM / LOW), location and fix. Any conflict with the constitution is CRITICAL. Fixes only after he approves.

**implement**: first reads checklist status as a gate and asks if items are open; then works task by task, marking `[X]`.

**converge**: compares the real code with spec, plan and tasks; only appends new tasks for what's missing or partial (never edits code, never rewrites tasks). Loop implement → converge until "Converged".

Active feature lives in `.specify/feature.json`; switching git branch alone does not change it.

## 4. Bug and idea flows
```
/speckit-bug-assess "symptom" slug=x  →  /speckit-bug-fix slug=x  →  /speckit-bug-test slug=x
/speckit-assess-intake "idea" slug=y → -research → -define → -shape → -decide slug=y
```
Bug reports go to `.specify/bugs/<slug>/`. Assessments go to `.specify/assessments/<slug>/`; fix unknowns by editing those files, not rerunning stages. A `go` hands `decision.md` to specify. A documented `kill` is a good result too.

## 5. How to work it
- Strongest model for constitution, specify, clarify and plan; a cheaper model can grind through implement once tasks are exact.
- Start Spec Kit yourself whenever a build, bug fix or idea check comes up; never ask him to type commands or pick technical options. Run each step, then bring him only what needs his call (clarify questions, approvals), in plain words. Never jump to code before tasks exist.
- Report at the end: what changed, the converge verdict, which checks ran with their numbers, each claim labelled measured / inferred / guessed.