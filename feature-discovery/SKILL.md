---
name: feature-discovery
description: Pre-plan discovery workflow for features whose viability depends on third-party integrations, platform policies, or unfamiliar constraints — reads product specs, scopes the codebase (monorepo-aware), runs deep parallel research per named integration to surface real limits/quotas/gotchas, reads the current state of the relevant code, then dispatches an adversarial panel that tries to break the proposed approach along three lenses (constraints & policy, edge cases & failure modes, alternatives & prior art). Produces a `.discovery/<slug>/discovery.html` decision artifact that captures constraints, weighed architecture options, surfaced edge cases, and open questions — NOT a build plan. Use this whenever the user has a feature idea that involves external integrations (Stripe, RevenueCat, IAP, Firebase, Supabase, AI providers, payments, auth, etc.), platform-specific rules (App Store / Play Store policies), or an architecture they aren't yet sure will hold — including "/feature-discovery", "vamos descobrir se essa feature funciona", "quero pressure-testar essa ideia", "que restrições X tem?", "que edge cases eu não vi nessa feature?", "quais as gotchas de integrar com X", "let's pressure-test this feature", "what constraints does X impose", or "help me argue against this approach before I commit". This runs BEFORE `plan-phases` — its output feeds the plan when the user commits to a direction. Do NOT use for bug fixes, small tweaks, or features where the architecture is already settled — for those, go straight to `plan-phases` or just do the work.
---

# Feature Discovery

The step *before* the plan. You have an idea, some integrations in mind, and an architecture that might or might not survive contact with reality. **This skill exists to break the idea on purpose, cheaply, before a plan is written.** A great "we can't do it this way" here is worth ten polished plans for the wrong approach.

The goal is a **decision-ready artifact** — not a build plan. When discovery ends, the user knows:

- Which third-party limits, quotas, and policies actually apply to their feature
- Where the current codebase would touch the new work, and where it would push back
- What edge cases and failure modes the team almost certainly hadn't thought of
- Which architecture options survived pressure-testing and how they compare
- Whether the next step is `plan-phases`, a pivot, or "don't build"

This is deliberately conversational and adversarial. If the discovery process doesn't make the user say "oh, we missed that" at least once, it didn't do its job.

Everything lives in one folder (slug is a short kebab-case name for the feature, proposed by you and renamable by the user):

```
.discovery/<slug>/
├── specs.md                     ← distilled specs + scope — Step 1
├── integrations/                ← one file per named third-party — Step 2
│   ├── stripe.md
│   ├── stripe-connect.md
│   ├── revenue-cat.md
│   └── iap.md
├── codebase.md                  ← current state of the scoped area — Step 3
├── panel.md                     ← adversarial panel findings + resolutions — Step 4
└── discovery.html               ← the reviewable decision artifact — Gate
```

`.discovery/` is working scaffolding, not shipped code — add it to `.gitignore` if the project tracks git.

---

## Step 1: Read the specs and set the scope

Same discipline as `plan-phases` Step 0, because you can't pressure-test a feature you don't clearly understand.

**A. Read the specs.** Look for and read anything that exists:

- **In-repo** — `SPEC.md`, `PRD.md`, `REQUIREMENTS.md`, `docs/`, `specs/`, `requirements/`, `product/`, `design/`, or a `README.md` that documents product requirements
- **External** — Notion, Linear, Figma, Google Docs referenced by the user (fetch via WebFetch or ask them to paste)
- **Nothing found?** — ask directly: *"Existe uma spec ou documento de requisitos para essa feature? Se sim, me passa. Se não, vamos alinhar o escopo verbalmente antes."*

**B. Set the scope.** Same monorepo-detection logic as `plan-phases`: check for `apps/*`, `packages/*`, `services/*`, workspaces in `package.json`/`pnpm-workspace.yaml`/`turbo.json`. Then use `AskUserQuestion` (multi-select) to confirm which parts the feature touches — include "todas" and "não tenho certeza — investigue" as options. Or accept an explicit scope from the prompt.

Write **`specs.md`** with: distilled requirements, acceptance criteria, constraints from the spec, **Scope: <list of paths>** at the top, and **Named integrations:** — a list of every third-party service the feature will touch (Stripe, RevenueCat, IAP, Firebase, etc.). If the user didn't name any and the feature obviously needs some, ask which ones are in play before proceeding.

---

## Step 2: Deep parallel research — one agent per integration

**This is the heart of the skill.** Third-party constraints are where features quietly die — SKU limits, revenue-share cuts, policy prohibitions, quota walls, "you can't do that on iOS." The research must be targeted, parallel, and *adversarial toward the proposed approach* — you're not surveying the integration, you're stress-testing whether it can do what this feature needs.

For each integration named in `specs.md`, dispatch **one research agent in parallel** with a briefing that includes:

- **What the feature wants from this integration** — the specific use case, drawn from `specs.md`. Not "we'll use Stripe" but "creator-scoped monthly + annual subscriptions with revenue split back to the creator."
- **The five questions every research agent must answer**:
  1. **Hard limits & quotas** — what caps exist? (SKU counts, product counts, API rate limits, entitlement counts, tier ceilings, per-user or per-account maxima)
  2. **Policy & compliance** — what does the platform *prohibit* or *require*? (App Store / Play Store rules for the mobile side, KYC / tax rules for payments, data-residency, consent requirements)
  3. **Pricing & revenue model** — fees, cuts, minimum payouts, hidden costs at scale
  4. **Known gotchas & industry patterns** — what do apps like <name a competitor or comparable product> do to solve this? Where do people hit walls in production? Search for engineering blog posts, StackOverflow, GitHub issues, RevenueCat/Stripe official guides on this specific pattern
  5. **Alternatives to consider** — if this integration is a bad fit for the use case, what's used instead by comparable products?
- **Adversarial framing** — end the prompt with: *"Assume this integration is the wrong choice for the use case unless proven otherwise. Look hardest for the reasons this fails at scale, in policy review, or economically."*

Each agent writes its findings to **`integrations/<name>.md`** with sections mirroring the five questions. Findings must cite sources (URLs, doc paths) — unsourced constraints get flagged for verification.

**For particularly gnarly integrations** (unfamiliar territory, big scope, likely to make-or-break the feature), invoke the `deep-research` skill via `Skill({skill: "deep-research", args: "<question>"})` instead — you get the full fan-out + adversarial-verify treatment. Reserve this for the 1–2 integrations that actually warrant it; don't do it for everything.

---

## Step 3: Codebase reality check

The research tells you what the third parties allow. The codebase tells you what actually happens today. Dispatch `Explore` agents in parallel — **one per scoped area** (from Step 1) — with a briefing that includes the feature description and asks specifically:

- What already exists in this area that touches the same concerns? (existing auth, billing, subscription state, payment webhooks, entitlement checks)
- What conventions, patterns, or utilities would new code need to follow?
- Where would the feature's new code physically live?
- What in the current code would need to change or be extended?
- What in the current code would push back — assumptions baked in that the new feature would violate?

Write findings to **`codebase.md`**, organized by scoped area. Keep it grounded: cite file paths, function names, line numbers where relevant.

---

## Step 4: Adversarial panel — three lenses trying to kill the idea

Now assemble what you have (`specs.md` + `integrations/*.md` + `codebase.md`) and construct a **draft approach** — one paragraph summarizing how the feature would be built given everything discovered so far. This is what the panel attacks.

Dispatch **three panelists in parallel**, each starved of context beyond what they need for their lens. Give each: the draft approach, `specs.md`, the relevant `integrations/*.md`, and `codebase.md`. Tell each to be skeptical and specific — findings must cite the constraint or code that supports them.

- **Panelist 1 — Constraints & policy.** Does the draft approach actually fit inside the third-party limits and platform policies documented in Step 2? Where does it violate a hard cap, quota, or policy? Where does it assume behavior the docs don't actually promise? Flag anything the research surfaced that the draft ignores.
- **Panelist 2 — Edge cases & failure modes.** What happens when: a payment fails mid-flow? A user refunds/chargebacks? A subscription expires while offline? Two devices try to purchase simultaneously? The third-party service is down? A user changes their plan? Legal / data-deletion requests? What happens at 10x scale? What states can the system get stuck in?
- **Panelist 3 — Alternatives & prior art.** Given what Step 2 found about how comparable products solve this — is the draft approach genuinely the best fit, or is it "the first one we thought of"? What would a materially different architecture look like (e.g. virtual currency vs. subscriptions, platform-native vs. third-party billing, server-managed vs. client-managed entitlements)? What are the trade-offs?

Each panelist returns concrete findings. Collect them into **`panel.md`** organized by lens.

Then **decide what's real**: some findings will be genuine blockers, some soft concerns, some false positives. Group findings into: `[blocker]`, `[significant]`, `[minor]`, `[false positive]` — with a one-line reasoning for each classification.

If blockers exist, the draft approach doesn't survive. **Iterate**: revise the draft approach to address blockers, re-run the panel (or just the affected lens), capped at ~2 rounds so it converges. If after 2 rounds blockers remain, that's a signal — surface the finding rather than force a bad plan.

---

## Step 5: Discovery artifact → 🚦 Gate

Now write the **decision-ready `discovery.html`** using the **`felipe/html-gen`** skill (dark studio design system — deep navy, indigo accent, sidebar TOC, typed content blocks). This is what the user reviews to actually decide what to do. It must include:

- **Title + one-paragraph feature summary** — anchored to `specs.md`
- **Scope** — which parts of the repo this touches, which named integrations are in play
- **Per-integration constraint summary** — one section per integration, distilled from `integrations/*.md`, leading with hard limits/quotas and policy walls. Link back to the full file.
- **Codebase reality** — where the feature would land, what conventions apply, what changes in existing code. Distilled from `codebase.md`.
- **Architecture options weighed** — the surviving approach *and* the alternatives from Panelist 3, side-by-side, with trade-offs. This is where the user actually chooses.
- **Panel findings — what got surfaced** — the `[blocker]` and `[significant]` items from `panel.md`, and how each was resolved (approach change, accepted risk, or open question).
- **Open questions** — anything the discovery *couldn't* resolve and that a human decision or further spike would clarify.
- **Recommended next step** — one of:
  - ✅ **Direction is solid → run `/plan-phases`** with `.discovery/<slug>/` as input
  - ↩️ **Pivot required → re-run discovery** with the new approach
  - 🛑 **Don't build → here's why**, plus what would need to change to reconsider

Present it: a short prose summary in chat plus a pointer to `.discovery/<slug>/discovery.html`. **Stop and wait for the user to react.** Iterate on the HTML if they push back or want more detail.

---

## Handoff to `plan-phases`

If the user accepts the direction and wants to build, they invoke `/plan-phases` next. In your handoff message, tell them to reference `.discovery/<slug>/` in the plan prompt — e.g. *"vamos planejar essa feature seguindo `.discovery/creator-subscriptions/`"* — so the plan skill inherits the specs, scope, constraints, and chosen approach without re-discovering them. The plan's `specs.md` should link back to the discovery folder.

---

## Notes

- **This is discovery, not planning.** If you find yourself writing phases or task lists, stop — that belongs to `plan-phases`. The output here is a decision, not a build sequence.
- **Adversarial framing is the point.** If the panel finds nothing, either the feature is genuinely well-understood (rare) or the panelists were too soft — re-run with sharper prompts.
- **Cite everything.** A constraint without a source is a guess. Every hard limit, policy quote, or "known gotcha" in `discovery.html` should trace back to a URL or doc citation in the integrations files.
- **One discovery at a time.** If the feature is really two features tangled together (e.g. "subscriptions + virtual currency + tipping"), split them and discover each — a discovery that tries to hold three feature scopes at once produces a muddy artifact and a muddier decision.
- **Resuming later?** Read `.discovery/<slug>/discovery.html` and the file statuses to see where things stand, then pick up from the first incomplete step.
