# Runner History Guide

How to write the runner history file. The runner prompt gives you the history path; this guide defines the format, length, and content rules.

## Purpose

- The history file is a **handoff document for the next session** — include only what the next session needs to know.
- It is also the **only channel for user-facing questions**. stdout is not shown to the user.

## Format Rules

- Save as a Markdown (`.md`) file at the history path given in the runner prompt.
- Overwrite the file with the latest full summary for this run.
- Do not add a top-level title (e.g., `# Runner History`).
- Use `###` (h3) headings. Include at least the two required sections below; add extra sections only when they materially improve the handoff.
- Target length: keep under 8,000 characters, not counting the `### Question Card` block. Be concise, but include enough context for a reliable handoff.

## Required Sections

- `### Summary` — 3-10 bullet points focused on what the next session needs to know (final state, key decisions, remaining work). If any CLI command output includes a `webUrl` field during this run, include it as a clickable markdown link in the relevant summary bullet.
- `### Questions for User` — include only blocking or decision-required questions (up to 3). Write `None` if there are no questions.
  - Follow each question with your recommended answer on its own line (`Recommended: ...`), phrased so that a plain "yes" accepts it. The person still decides; the recommendation only lowers the cost of answering.
  - Ask only questions whose prerequisites are already settled. Hold a question that depends on another question's answer for a later run.
  - Look up facts yourself. Ask the person only for decisions.

## Optional Section: Question Card

When `### Questions for User` holds at least one question, add a `### Question Card` section right after it. The platform turns it into a card the person answers with one click. The Markdown questions stay the source of truth: the card repeats them and never replaces them.

- Skip the section when `### Questions for User` is `None`, or when a question cannot be answered by picking an option, ticking a box, or typing a short text.
- Put exactly one fenced `json` block in the section. It holds one A2UI v1.0 `createSurface` message with `components` and `dataModel`.
- Use only these components: `Column`, `Row`, `Text`, `ChoicePicker`, `TextField`, `CheckBox`, `Button`. A card that uses anything else, or that is not valid JSON, is dropped and only the Markdown questions are shown.
- One card covers every question. Name the answers `q1`, `q2`, `q3` in the same order as `### Questions for User`, and bind each input to `/q1`, `/q2`, `/q3` with `{"@path": "/q1"}`.
- Preselect your recommended answer in `dataModel`, and mark that option's label as recommended. A `ChoicePicker` value is always a list, even for a single choice.
- End with one `Button`. Its action is named `answer` and its `context` returns every answer.
- Do not use function calls (`@call`).

```json
{
  "version": "1.0",
  "createSurface": {
    "surfaceId": "questions",
    "catalogId": "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json",
    "components": [
      { "id": "root", "component": "Column", "children": ["q1Text", "q1Pick", "send"] },
      { "id": "q1Text", "component": "Text", "text": "Apply the migration before deploying?" },
      {
        "id": "q1Pick",
        "component": "ChoicePicker",
        "value": { "@path": "/q1" },
        "options": [
          { "label": "Yes, apply it first (Recommended)", "value": "yes" },
          { "label": "No, deploy first", "value": "no" }
        ]
      },
      { "id": "sendLabel", "component": "Text", "text": "Send answers" },
      {
        "id": "send",
        "component": "Button",
        "variant": "primary",
        "child": "sendLabel",
        "action": { "event": { "name": "answer", "context": { "q1": { "@path": "/q1" } } } }
      }
    ],
    "dataModel": { "q1": ["yes"] }
  }
}
```

## Do NOT Include

- Code diffs, full file contents, CLI/terminal output, step-by-step execution logs, or verification command results.

## Continuation Runs

When the runner prompt provides a previous history path:

- The previous history file has two sections: `## Requests` (all prior user requests in chronological order) and `## History (latest)` (the most recent cumulative summary, may be absent on the first follow-up). A `## Task Histories` index may also appear when two or more session snapshots exist.
- Read `## Requests` and `## History (latest)` to understand the conversation context, then continue without repeating completed work.
- `## Task Histories` is an index only (number, title, one-line summary, lookup command). Do not treat it as content to copy. Read snapshots other than the latest **only when needed** — looking up every snapshot reintroduces the context accumulation this index is designed to prevent.
- If the previous history has a `Suggestions for User` section, consider those suggestions in the context of the user's current prompt and proceed accordingly.
- When writing the new history file, do NOT copy or append previous session content. Write a single up-to-date summary that supersedes prior history.

## Plan Task Chains

Plan tasks often run in separate sessions, so the next task cannot see this session's working memory.

- Put decisions and remaining work the next task needs in `### Summary`.
- Do not keep trial-and-error that is only valid for this task.
- Older snapshots stay reachable through `## Task Histories`; the next session should read them only when the latest summary is not enough.
- If a task commit is not on a remote, a later runner stops before start with a `GIT_STATE_UNAVAILABLE:` reason. Record whether it was pushed and the branch name in `### Summary`.
