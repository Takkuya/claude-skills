---
name: create-dev-task
description: Creates a Notion development task from a roadmap item using the Codeleap "new development task" template. Fetches the template at runtime to learn its structure (properties + content sections), reads the roadmap item (Notion URL, Google Drive link, or pasted text), then explores the codebase to surface edge cases, related flows, existing states, and assumptions the roadmap didn't mention — enriching the task with real-world scenarios before creating it. Use whenever the user wants to turn a roadmap item into a development task in Notion — including "/create-dev-task", "cria task de dev", "criar task no Notion", "turn this into a dev task", "register this feature as a task", "adiciona essa task no board", or pastes a roadmap item and asks to track it. Always writes all task content in English regardless of the conversation language. This skill is for FEATURE/CHANGE work using the "new development task" template — NOT for bugs (those need a different template) and NOT for filling an already-created empty task (this creates fresh pages).
---

# create-dev-task

## Purpose

Read one roadmap item, learn the "new development task" template structure from Notion, explore the codebase to enrich the task with real scenarios, and create a well-structured page in the target Notion database. The goal is a task that reads *concretely* — a designer or PM understands what's being built, and a developer opening it knows where the work lives in the code.

Always write task content in **English**, regardless of the language the user speaks in the conversation. Codeleap workspace convention.

---

## Step 1 — Gather inputs

You need three things before creating anything:

1. **The roadmap item** — the user may paste text, share a Notion link, a Google Drive link, or point to a file. Read/fetch the content and extract every requirement, constraint, and detail.
2. **The target database or parent page** — where the task should be created. If not specified, ask: *"Which Notion database should I create this task in?"* Use `notion-search` to find it if only a partial name is given, and confirm with the user before writing.
3. **The template reference (optional but preferred)** — if the user provides a link to the "new development task" template, use it directly. Otherwise, use `notion-search` for `"new development task"` within the Codeleap workspace and confirm the match with the user before proceeding.

---

## Step 2 — Learn the template structure

**Do not hardcode assumptions about the template.** Fetch the "new development task" template with `notion-fetch` and read:

- Every **property** on the page (Name, Status, Priority, Estimate, Assignee, Tags, Sprint, Epic, etc.) — capture the name and expected value type for each
- Every **content section** the template ships with (headings, callouts, tables, toggles) — capture the section titles and any placeholder text that hints at what belongs there
- Any **defaults or hints** the template author baked in (e.g., a Status of "Backlog", a placeholder "Requirements table" with columns already set up)

Write a brief mental model of the template's shape before moving on. If the template can't be fetched (missing access, deleted, moved), stop and ask the user to link it directly.

---

## Step 3 — Explore the codebase

Before writing any task content, explore the repository to discover **edge cases, related flows, existing states, and baked-in assumptions** that the roadmap item didn't mention. The goal is not to detail implementation — it's to make sure the task reflects how the feature actually behaves today.

**What to look for:**

- **Existing states and variations** — Does the affected feature already handle empty states, loading, errors, permissions, offline, or platform-specific branches? A change must not break any of these.
- **Related flows that could be impacted** — Are there other screens, flows, or user actions that share the same data or UI? A change here could ripple.
- **Edge cases visible in the current code** — TODOs, conditional logic for specific user types, iOS-vs-Android branches, feature flags, permission checks — these expose scenarios the roadmap didn't account for.
- **Assumptions baked in** — Does existing code assume a certain data shape, min/max counts, a user role? If the task changes the data or flow, those assumptions may no longer hold.

**How to explore:** Use `Bash` (`find`, `grep`), `Read`, and (if available) `Explore` agents. Start from keywords in the roadmap item and follow the strongest leads. You don't need to read everything — focus on areas most likely to surface missed scenarios.

**Monorepo scoping:** if the roadmap item is clearly bounded to one app/service (mobile-only, api-only), scope the exploration there. If it crosses layers (feature that needs UI + endpoint), explore both.

**What to do with what you find:** enrich the four template fields (see Step 4) — **without exposing technical details**:

- Add overlooked user-facing scenarios and edge cases as bullets under **"What it looks like when done"** (e.g., "Preview falls back gracefully when the URL is unreachable", "Empty state is unaffected", "Works in dark mode")
- Note related flows that could regress under **"Additional information"** (e.g., "Message reactions share the same renderer — verify they still work")
- Flag real **blockers or dependencies** under **"Additional information"** in plain language (e.g., "Requires the link-unfurl service to be enabled in staging first"), not as code references
- If Step 3 reveals the feature already partly exists, note that in the **"Overall description"** so the developer isn't surprised

Keep the task readable by a designer or PM — **no file paths, no function names, no code snippets** in the output. The codebase is your research tool, not your output.

If the codebase isn't available (no git repo, no file access), skip this step and note in the Overview that scenarios weren't verified against code.

---

## Step 4 — Fill the template

The "new development task" template is deliberately minimal — a title, a small set of properties, and **four content fields**. Fill each concretely; a designer or PM should be able to open the page and understand the work without asking follow-up questions.

### Properties

| Property | How to set it |
|---|---|
| `Name` | Task title in English, concise, action-oriented (e.g., "Add link previews to Rick chat messages") |
| `Status` | `"1. Backlog"` if that option exists on the property, otherwise `"2. To-do"` (whichever is the earliest board column) |
| `Priority` | Default `"✅ Regular"`. Escalate to `"🔥 High"` if the roadmap flags production-critical urgency, downgrade to `"❄️ Low"` if the roadmap says it's a nice-to-have |
| `Assignee` | Only fill if the roadmap explicitly assigns someone (mention by @user). Otherwise leave blank. |
| `Project` / `Dev Project` / `Circles` / `Area` / `Deliverables` / `Release` | Only fill if the roadmap item mentions one and you can resolve it via `notion-search`. Otherwise leave blank — the task owner sets these. |
| `PR` / `Due date` | Leave blank. |

Any auto-generated property (`ID`, `Created`, `Created by`, `Last edited`, `Last edited by`, `Info`) is not set by you — Notion fills them.

### Content — the four fields

Fill **all four** fields. If a field truly doesn't apply, write a one-line "N/A — <why>" rather than leaving the heading with a dash placeholder.

Keep the top **callout** intact: `ℹ️ Please fill the fields below and attach screenshots as necessary.`

Then, in this exact order:

**Related roadmap item (please paste link)**
- The URL to the source roadmap item (Notion page, Google Drive doc, or ticket). If the roadmap came from pasted text with no URL, write `"Provided as pasted text — no source link"`.

**Overall description**
- 2–4 sentences describing *what* is being built and *why*. Ground it in the user-facing change, not the implementation. Include the *motivation* the roadmap gives.
- If the codebase exploration in Step 3 revealed that this feature already partly exists (or overlaps with existing behavior), note that here in plain language — e.g., *"The chat already renders plain-text URLs but does not currently unfurl them into previews."*

**What it looks like when done**
- The **acceptance criteria** — what the user experiences when the feature is shipped. Bullet list, each bullet a concrete observable behavior.
- Include **edge cases and scenarios surfaced in Step 3**, phrased as behaviors — e.g., *"Preview handles the case where the URL is unreachable — falls back to plain link, no broken UI"*, *"Preview renders correctly in dark mode"*, *"Empty message state is unaffected"*.
- If designs (Figma) are attached, reference them here: *"Matches Figma: <link>"*.
- Write in plain language — no code, no file paths, no function names.

**Additional information**
- Anything else the developer picking up the task needs to know that didn't fit above:
  - **Blockers or dependencies** — other tasks that must ship first, permissions/API keys/secrets that must be provisioned, external approvals
  - **Related flows to check for regressions** — surfaced from Step 3 (e.g., *"Message reactions and reply threading share the same message renderer — verify they still work"*)
  - **Constraints from the roadmap** — platform-specific, feature flags, rollout notes
  - **Open questions** — anything the roadmap left ambiguous that the task owner should resolve before starting
- If truly none of the above applies, write `"No additional context — the two sections above cover everything."`

### General rules

- **Write everything in English**, regardless of the conversation language
- **No technical details in the output** — no file paths, function names, or code snippets. The codebase exploration in Step 3 informs *what* to write, not *how* it's phrased
- **Every field gets filled** — the template exists to force clarity; blank fields defeat the point
- **If the template structure has changed** since this skill was last updated (extra fields, renamed sections), adapt to what Step 2 actually fetched — do not force the four fields above if the real template now has more or fewer

---

## Step 5 — Create and confirm

Use `notion-create-pages` to create the page in the target database with the properties and content assembled in Step 4.

After creation, reply with:

```
✅ Dev task created: [<Task title>](<notion_url>)

**Template:** new development task
**Status:** <value>
**Priority:** <value>
**Roadmap source:** <link or "pasted text">
**Acceptance criteria:** <N bullets>
**Codebase scenarios added:** <N | "codebase not available">
**Additional context:** <"filled" | "N/A">
```

If creation fails, explain the error and suggest what to fix (missing permission, wrong database, invalid property value).

---

## Edge cases

- **Multiple items pasted at once**: process only the first. After creating it, ask: *"Should I create a task for the next item too?"*
- **Ambiguous target database**: if the user gives a partial name, use `notion-search` and confirm before writing.
- **Item is too large / epic**: flag it — *"This looks like it covers multiple independent features. I'd recommend splitting into separate tasks. Want me to create them one by one?"* — then proceed with one unless told otherwise.
- **Too vague to extract requirements**: ask the user to clarify before creating. A weak task is worse than no task.
- **User flows / scope not mentioned**: infer them from the requirements if possible and note in the page that they were inferred. Do not block — create the task with an "_Inferred — please review_" note.
- **Template not found**: don't guess a fallback structure. Ask the user for a direct link to the template.
- **This looks like a bug, not a feature**: stop and say so — *"Isso parece um bug, não uma feature. Essa skill usa o 'new development task' template. Quer criar como bug em outro template?"* — bugs belong in a different skill/template.

---

## Tools

- `notion-fetch` — read Notion pages, databases, and templates
- `notion-create-pages` — create the task page
- `notion-search` — find databases, pages, and templates by name
- `Bash` (`find`, `grep`) — locate relevant files in the codebase
- `Read` — inspect file contents to extract component names, function signatures, and patterns
- `Explore` (agent) — parallel search across the codebase when scope is large
