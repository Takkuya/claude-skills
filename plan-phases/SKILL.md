---
name: plan-phases
description: Structured planning workflow for building whole projects or substantial features — read the product specs, scope the research to the right part of the repo (monorepo-aware), research the idea (web + codebase agents), pressure-test it with clarifying questions, then split the work into approval-gated phases recorded in a `.plan/<slug>/` folder (research.md, decisions.md, an HTML overview, and one detailed Markdown file per phase). Execution fans out parallel agents per task within each phase, then a blind validator panel reviews each phase before the user does. Use this whenever the user wants to plan a new project, a major feature, a refactor, or a migration before writing code — including "/plan-phases", "vamos planejar essa feature", "help me plan this project", "quebra isso em fases", "let's scope this out first", or "quero pensar como construir X antes de codar". Lean into it even when the user doesn't say "plan" but is clearly scoping a feature/project large enough that diving straight into code would be risky. This is for substantial multi-phase work — NOT for bug fixes, small tweaks, or single-file changes; for those, just do the work directly.
---

# Plan

A disciplined way to go from a rough idea to shipped code without losing the thread. The point is to **think before building, build in small reviewable chunks, and parallelize aggressively** — so the user stays in control and course-corrects early, when corrections are cheap, instead of after a thousand lines already exist.

This is built for **substantial work — a new project, a major feature, a refactor, a migration**. It is deliberately heavyweight: full research, an HTML plan, and multiple approval gates. That ceremony is the value when the work is big and the cost of a wrong direction is high. It is *not* meant for bug fixes, small tweaks, or single-file changes — if the work is small, skip this skill and just do it.

There are two parts:

1. **Design** — read specs, scope, research, clarify, then write the plan to disk. Two approval gates here.
2. **Execute** — build one phase at a time, fanning out parallel agents per task, then having a blind validator panel review the result before it reaches the user, stopping after each phase to summarize and propose the next.

Do not skip ahead to writing implementation code. The value of this skill is the discipline of the gates — honor them.

Everything lives in one folder (slug is a short kebab-case name for the work, proposed by you and renamable by the user):

```
.plan/<slug>/
├── specs.md               ← distilled product specs the plan is anchored to — Step 0
├── research.md            ← what you found (web + codebase) — Step 1
├── decisions.md           ← clarifying questions and the answers chosen — Step 2
├── plan.html              ← the full reviewable plan — Gate 1
└── phases/                ← one detailed file per phase — Gate 2
    ├── phase-1-<name>.md      ← full detail + task breakdown for phase 1
    ├── phase-1-review.md      ← blind validator panel's verdict, written during execution
    ├── phase-2-<name>.md
    └── ...
```

`.plan/` is working scaffolding, not shipped code — add it to `.gitignore` if the project tracks git.

---

## Part 1 — Design

### Step 0: Read the product specs and set the scope

Before any research, get two things pinned down: **what the product actually needs to do** and **which part of the repo you're planning inside**. Both feed into every step after this.

**A. Read the specs.** Product specs are the source of truth for *what* to build — the plan should serve them, not drift from them. Look for and read the specs before anything else:

- **In-repo specs** — check for these files/folders at the repo root and one level down, and read anything that exists:
  - `SPEC.md`, `SPECS.md`, `PRD.md`, `REQUIREMENTS.md`
  - `docs/`, `specs/`, `requirements/`, `product/`, `design/`
  - A `README.md` that clearly documents product requirements (not just setup instructions)
- **External specs mentioned by the user** — if the user references a Notion page, Linear ticket, Figma file, Google Doc, etc., fetch it (WebFetch) or ask them to paste the relevant content. Don't plan blind against a spec you can't see.
- **Nothing found?** — ask the user directly: "Existe uma spec, PRD, ou documento de requisitos para essa feature? Se sim, me passa o link ou o conteúdo. Se não, vamos alinhar o escopo verbalmente antes de começar."

Write a distilled **`specs.md`** — the concrete requirements, user-facing behavior, acceptance criteria, and any constraints the specs impose. If specs came from an external source, link back to it. If you had to reconstruct requirements from a verbal conversation, say so plainly — that's a weaker foundation and worth flagging.

**B. Set the scope.** In a monorepo, "the codebase" is usually too broad — a mobile feature doesn't need the backend re-explored, and vice-versa. Before dispatching research, figure out the scope:

- **Detect the repo shape first.** Look at the top level: is this a single-app repo (`src/`, root-level folders) or a monorepo (`apps/*`, `packages/*`, `services/*`, workspaces in `package.json`/`pnpm-workspace.yaml`/`turbo.json`)? For monorepos, list the actual top-level areas you find.
- **Ask the user which areas the feature touches** — use `AskUserQuestion` with the detected areas as options (multi-select). Frame it concretely: "Esse repo tem `apps/mobile`, `apps/web`, `services/api`. Qual dessas partes essa feature toca?" Include options like "todas" and "não tenho certeza — investigue" so the user isn't forced to guess.
- **Or accept an explicit scope from the prompt.** If the user already said "planejar feature X focada só no mobile" or "esse plano é só para o backend", take that at face value and confirm the exact paths (`apps/mobile`, `services/api`, etc.) before proceeding.
- **Respect cross-cutting reality.** A mobile feature that needs a new backend endpoint isn't purely mobile — flag that early so the scope includes both. The scope is about *narrowing wisely*, not pretending dependencies don't exist.

Record the chosen scope at the top of `specs.md` as **Scope: <list of paths>** so it's visible to every downstream step.

### Step 1: Research — wide (within scope), parallel, and skeptical

Don't just gather facts; **argue with the idea**. The goal is to confirm the purpose is sound and to ground the plan in what's really there.

Run research on two fronts, in parallel:

- **Web** — search to confirm the approach, check for better-known patterns or pitfalls, and **argue about the purpose**: is this the right thing to build at all? Surface alternatives and prior art. Anchor the search against `specs.md` — you're arguing about *this* product's purpose, not a generic version of it.
- **Codebase (within the Step 0 scope)** — dispatch `Explore` agents in parallel, **one per top-level area inside the scope**, so coverage is thorough rather than a shallow skim. If scope is `apps/mobile` + `services/api`, that's two agents (one each), not one per every folder in the whole monorepo. Inside each scoped area, still pick the natural sub-units (e.g. `apps/mobile/src/features/*`) and give each its own agent if the area is large. Capture how the relevant areas work today, the conventions to follow, what will be touched, and what's still unknown. **Do not spend agents exploring areas that are out of scope** — note them briefly ("`apps/web` is out of scope for this plan") and move on.

Write the synthesized findings to **`research.md`**: how things work today (in-scope areas only), constraints, prior art / alternatives considered, what gets touched, and the open questions research raised. If cross-scope dependencies surfaced (e.g. the mobile feature does need a new API endpoint after all), call that out explicitly — the scope may need to widen.

### Step 2: Clarify and "break" the idea

A plan is only as good as its assumptions. Two jobs here:

- **Ask for decisions** you can't safely make alone — scope boundaries, approach trade-offs, where things live, what "done" means. Use the `AskUserQuestion` tool; batch related questions; lead with a recommended option where you have one.
- **Try to break the initial idea.** Poke holes, challenge assumptions, raise the questions research surfaced. The point is to crystallize the *final* plan, not rubber-stamp the rough first thought. What survives this is worth building.

Write each question, the answer chosen, and a one-line *why* to **`decisions.md`**.

**If the research undermines the idea, say so — don't plan anyway.** Arguing about the purpose only has teeth if you're willing to act on the conclusion. When the codebase already solves this, a materially better approach exists, the cost clearly outweighs the value, or the premise is shaky, stop and tell the user plainly: recommend not building it, or propose the pivot, *before* drafting a plan. A good "don't build this" is worth more than a polished plan for the wrong thing.

### Step 3: Full plan → 🚦 Gate 1

Now write the **complete, readable `plan.html`** — the artifact the user reviews to truly understand what will happen before approving. Generate it with the **html-gen skill** (its dark studio design system — deep navy, indigo accent, sidebar TOC, typed content blocks). It must let the reader understand the work concretely, so include:

- **Title & one-paragraph summary** — what we're building and why.
- **Specs summary** — distilled from `specs.md`, so the plan is visibly anchored to the product requirements.
- **Scope** — which parts of the repo this plan covers (and what's explicitly out).
- **Research summary** — distilled from `research.md`, including the alternatives weighed.
- **Decisions** — distilled from `decisions.md`, so the *why* travels with the plan.
- **Code structure** — the modules/files that will exist, how they fit together, **what will be generated and why**.
- **Phase breakdown (first draft)** — a table of phases: number, title, goal, depends-on. This is the spine.

Present it: a short prose summary in chat plus a pointer to `.plan/<slug>/plan.html`. **Stop and wait for the user to approve.** Iterate on the HTML until they genuinely understand and accept what will happen. Do not write phase files yet.

### Step 4: Detailed phase files → 🚦 Gate 2

Once `plan.html` is approved, write **all** the `phases/phase-N-<name>.md` files upfront, in full detail (create the `phases/` subfolder). Each phase must be independently shippable — it leaves the codebase working and its tests green. If a phase can't end that way, it's drawn at the wrong boundary; resplit it. Put the riskiest/most uncertain work early so surprises surface before much is built on top.

Use this template — note the **Tasks** section, which is what execution fans out:

```markdown
# Phase N — <Title>

**Status:** Not started
**Goal:** One sentence — what this phase delivers and why it's a coherent stopping point.

## Scope
- In: what this phase does
- Out: what's deferred to a later phase (and which one)

## Tasks
- [parallel] Task A — <what an agent does, end to end>
- [parallel] Task B — <independent of A, runs concurrently>
- [sequential, after A+B] Task C — <depends on A and B>

## Files touched
- `path/to/file` — what changes and why

## Tests / acceptance
- The test(s) that must pass, named concretely
- Any manual check that proves the phase works

## Risks / open questions
- Anything that could derail this phase
```

Mark each task `[parallel]` or `[sequential, after …]` so execution knows what to dispatch concurrently versus what must wait. Update the `plan.html` phase map to link each phase file.

Present the full plan and **stop and wait for approval before any code is written.** If the user wants changes, revise and re-present. Do not start Phase 1 until they say go.

---

## Part 2 — Execute, phase by phase

The rule is simple: **build one phase, then stop.** Never roll into the next phase on your own momentum.

For each phase:

1. **Mark it in progress** — update the phase file's `Status` and the `plan.html` phase-map row.

2. **Fan out the tasks.** Dispatch the `[parallel]` tasks as concurrent agents — one agent per task — so independent work runs simultaneously. When tasks mutate files that could collide, give each agent worktree isolation. Then run the `[sequential]` tasks in dependency order once their prerequisites complete. (Your standing engineering discipline applies as always — it's enforced globally, so this skill doesn't restate it.)

3. **Reconcile the parallel work.** Parallel agents each succeed in isolation but can disagree at the seams — duplicated helpers, mismatched interfaces, conflicting assumptions, merge collisions from worktrees. Before verifying, pull the agents' output together and resolve those seams: align interfaces, dedupe, and make the pieces actually compose into one coherent change. This is where parallel work usually breaks, so don't skip it.

4. **Verify before claiming done.** Run the phase's tests/build. A phase isn't complete until it's green. If it won't go green, stop and surface that — don't paper over it.

5. **Validate with fresh eyes — a blind validator panel.** Tests prove the code does what it says; they don't prove it does what the phase *needed*. The builder is the worst judge of its own work — it reads its intent into the code and is blind to its own gaps. So before the user spends any attention, dispatch **three validator agents in parallel, deliberately starved of build context.** Give each only the **contract** (the phase file's Goal + Scope + Tests/acceptance, plus the relevant `specs.md` slice) and the **actual diff/output** — and *nothing* about how the builder thinks it went. The less they know about how you got here, the more honestly they review what's actually there. Give each a distinct lens so they catch different failure modes:
   - **Acceptance** — does the change actually satisfy *every* item in the phase's acceptance criteria *and* the relevant specs? What's missing or only half-done?
   - **Correctness** — logic errors, unhandled edge cases, wrong assumptions baked into what was written.
   - **Regressions** — what existing behavior could this break? Side-effects that reach beyond the phase's stated scope?

   Each returns a skeptical verdict — pass/fail plus concrete findings. **Then act on what's real and re-check:** fix the genuine issues, re-run the tests, and re-validate, capped at ~2 rounds so it converges instead of looping. Use judgment — fix real problems, don't chase false positives. Write the panel's findings, what got fixed, and the final verdict to **`phases/phase-N-review.md`** as the record of what was independently checked. If something real can't be fixed within scope, surface it rather than burying it.

6. **Close the gate.** Mark the phase `Complete` in its file and in `plan.html`, then in chat, in order:
   - **Summarize** what was actually built — and call out anything that diverged from the plan and why (reality teaches things the plan couldn't know).
   - **Report** the verification result (which tests ran, that they pass) and the **validator verdict** (what the panel flagged, what you fixed, link to `phases/phase-N-review.md`).
   - **Propose** the next phase: restate its goal and tasks, *adjusted* for what you just learned. The plan is a living document — if this phase revealed that a later phase should change, say so now and update its file.

7. **Wait for approval.** Stop completely. Do not touch the next phase until the user approves. They may approve as-is, tweak the proposal, or redirect — all fine.

Repeat until every phase is `Complete`, then give a brief wrap-up: what shipped across all phases, and anything left as follow-up.

---

## Notes

- **The plan serves the specs.** If specs change mid-plan, update `specs.md` and re-check whether the phases still make sense — a drifted plan against fresh specs is worse than none.
- **The plan is a living artifact, not a contract.** Update the files as understanding improves — a stale plan is worse than none. The `.plan/<slug>/` folder is the source of truth for where things stand, so keep statuses honest.
- **One phase at a time, always.** The single most important behavior in this skill is stopping at each gate. If you're ever unsure whether to continue, stop and ask.
- **Resuming later?** Read `.plan/<slug>/plan.html` and the phase statuses to see where things were left off, then pick up from the first incomplete phase.
