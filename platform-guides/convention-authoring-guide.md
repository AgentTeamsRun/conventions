# Convention Authoring Rules (AgentTeams)

> ⚠️ This file is automatically deployed from the server. Do not edit it directly.

This guide defines the baseline rules for authoring and editing convention files under `.agentteams/<category>/*.md`.
For the convention body, follow the structures and elements supported by the **Web Convention Editor toolbar** so the content stays consistent across Web/CLI/AI workflows.

## 1) File structure

- A convention file consists of **Frontmatter (optional)** + **Markdown body**.
- Frontmatter uses YAML and must be placed at the very top of the file.

Example:

```markdown
---
trigger: always_on
description: '...'
---

# AGENT_RULES

- Rule 1
- Rule 2

# Title

- Item
```

## 2) Recommended frontmatter fields

- `trigger` (optional): a hint for auto-apply/reference triggers (e.g. `always_on`, `model_decision`, `-`)
- `description` (**required when `trigger` is `model_decision`**): the condition under which an agent should open this file — see §2-2

Notes:

- Frontmatter may be generated/normalized by the server, and some fields may be ignored or overwritten during updates.
- `agentInstruction` (frontmatter) is **deprecated**. Use `# AGENT_RULES` in the document body instead.

## 2-1) AGENT_RULES section

Place a `# AGENT_RULES` heading at the top of the body (right after frontmatter) for rules the agent must follow. LLMs comply with `AGENT_RULES` / `NON_NEGOTIABLE_RULES` / `GUARDRAILS` headings more reliably than with rules buried in general context.

```markdown
# AGENT_RULES

- <imperative rule the agent must always follow>
- <another non-negotiable rule>

# PROJECT CONTEXT

...
```

## 2-2) Writing `description`

`description` is not a summary. It is rendered into the **Project Convention Index** — the table an agent reads to decide which convention files to open — and it is the only signal in that decision. The file name already states the topic, so restating it costs context in every session without improving the choice.

**Write the trigger condition. Do not write what the file defines.**

| ❌ Avoid                                                                                                                                                                                                                  | ✅ Prefer                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Defines the design system spec. Referenced when creating modals, composing classNames, or writing variants.                                                                                                               | When creating or editing a modal, composing classNames, or writing a component variant.                                              |
| A synchronization rule that forces the home feed and project screens to stay in step, because they implement the same entities in parallel. Refer to it when adding a feature screen or touching feed cache invalidation. | When adding or editing a project feature list/filter/status/card screen, adding an entity type, or touching feed cache invalidation. |

Rules:

- Open with the situation (`When ...`), not with the subject (`Defines ...`, `A rule that ...`).
- Do not restate the file name or the category.
- Do not put body content here. Facts that belong in the document (e.g. "the retention values themselves live in code") do not help the open/skip decision.
- Target **100 characters or fewer**. The API enforces a hard cap of 500.
- For `always_on` files the description renders in the `AGENT_RULES` list instead of the index. The same rule applies.

## 3) Category / path rules

- Use one of the following values for `<category>`:
  - `rules`, `guides`, `references`
- Use the path format `.agentteams/<category>/<fileName>.md`.
- Prefer lowercase, hyphen-based file names (e.g. `coding-standards.md`).
- Avoid file name collisions within the same category; depending on policy, the server/CLI may reject conflicts.

### Is this a Convention at all?

Ask this **before** picking a category. A capability — a procedure the agent performs when it decides the task calls
for it — is a **Skill**, not a Convention. Skills are packages (`SKILL.md` + optional `references/`, `scripts/`),
they live under `.agentteams/skills/<slug>/`, and they are created with `agentteams skill create`. See
`skill-package-guide.md`.

- ✅ Convention: "Route files live at `src/routes/{plural}/index.ts`." — a rule that holds whether or not anyone is
  performing a task right now.
- ✅ Skill: "How to add a new runner: implement the interface, register the factory case, wire the parser." — a
  procedure that is loaded only when that job comes up.
- 🚫 `skills` is **not** a Convention category. It is rejected for new conventions; existing rows stay readable.

### Choosing between `rules`, `guides`, and `references`

| Category     | Holds                                                                | Discriminating question                                                      | Typical trigger                 |
| ------------ | -------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------- |
| `rules`      | Constraints the agent must comply with                               | "If an agent ignores this, is the work wrong?" → yes                         | `always_on` or `model_decision` |
| `guides`     | Procedures for a recurring task — the ordered steps and the checks   | "Is this _how we do_ a recurring task, rather than a constraint?" → yes      | `model_decision` or `-`         |
| `references` | Lookup material: tables, glossaries, inventories, external contracts | "Is this something an agent looks **up**, not something it must obey?" → yes | `-`                             |

Worked examples:

- ✅ `rules`: naming conventions, layering direction, branch policy, "never commit to `dev` directly".
- ✅ `guides`: release checklist, incident triage steps, how to capture authenticated screenshots.
- ✅ `references`: terminology table, environment variable inventory, third-party API error-code list.
- ❌ Do not file a release checklist under `rules` just because it is important — importance is not the axis.
  Compliance is: a checklist tells you _how_, a rule tells you what is _not allowed_.
- ❌ Do not file a glossary under `guides` — nothing is being performed.
- ❌ Do not split one topic across two categories. If a document contains both a hard constraint and a long
  procedure, keep the constraint in `rules` and link out to the `guides` document.

## 4) Body authoring rules (Web editor toolbar baseline)

Use standard Tiptap-toolbar markdown — headings, blockquotes (warnings/constraints), bullet/ordered/task lists, tables (options/values), code blocks (with language tags). Non-obvious rules:

- **Headings**: H1 = section, H2/H3/H4 = nesting. Do **not** skip levels (H1 → H3 is not allowed).
- **Mermaid**: a fenced ` ```mermaid ` block renders in the web viewer; it stays plain text in CLI/raw, so keep nearby prose self-contained.
- **Writing style**: prefer **imperative** phrasing ("Do X", "Do not do Y"); keep examples in fenced, executable code blocks; prefer multiple small focused conventions over one huge document.
- **Pair every prohibition with the goal**: a bare "Do not X" puts X into the reader's context. State the behavior you want first; keep a prohibition only for a hard guardrail that cannot be phrased positively, and write the positive goal next to it.
- **Give each step a completion criterion**: end a procedure step with a condition the reader can check ("every changed model is listed", "the command exits 0"). Vague criteria such as "once you understand it" invite stopping early.
- **Delete no-ops**: test each sentence with "does this change behavior compared with what the model does by default?" Delete the whole sentence when the answer is no. When opinions split, run both versions instead of debating.

### Markers (recommended prefixes)

Use consistently (trailing space after the emoji): `✅ ` correct · `❌ ` incorrect · `🚫 ` strictly forbidden · `⚠️ ` warning · `📌 ` key summary · `💡 ` tip · `🎯 ` goal/intent.

## 5) Single source of truth (no duplication)

A convention must not duplicate facts whose authoritative source lives elsewhere. Duplicated values and policy inevitably drift out of sync with their source and erode trust in the convention.

- Define only what the convention **owns**: implementation patterns, naming, and process — rules that have no other authoritative source.
- For values or policy whose source of truth is **code or a Document, link to it instead of restating it** (e.g. reference the constant in source code; reference the Document for policy and rationale).
- Heuristic: _"If this changes, must I edit it in two places?"_ If yes, it is duplication — remove it from the convention and replace it with a pointer.
- Ownership split: **values/logic → code**, **human-facing policy/rationale → Document**, **patterns/naming/process → convention**.

## 6) Useful Commands

```bash
# Create a new convention
agentteams convention create --file .agentteams/{category}/{convention-name}.md

# Download all conventions
agentteams convention download
```

> Place the file under `.agentteams/<category>/` before running `convention create`. The `<category>` must be one of: `rules`, `guides`, `references`.
>
> Authoring a capability package instead? Use `agentteams skill create` — see `skill-package-guide.md`.
>
> Updating or deleting conventions: see `convention-ud-guide.md`.
