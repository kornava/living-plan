# living-plan — file format

One intent = one Markdown file: `PLANS/<id>.md` (e.g. `PLANS/ai-agency.md`).
The same file is read by a human (Obsidian), by the UI (rendered) and by an agent (plain text).

## Front matter (YAML)

| field | meaning |
|---|---|
| `id` | slug — matches the file name |
| `title` | one line, the human name of the intent |
| `status` | `active` · `paused` · `achieved` · `dropped` |
| `created` | YYYY-MM-DD |
| `reviewed` | date of the last Challenger pass |
| `review_by` | when the next review is due |
| `goal` | the outcome, measurable if possible |
| `limits` | list of constraints / preferences (shown as chips) |

## Body

```text
# <title>

<the need, one short paragraph — no solution, no tool names>

## Paths

### <path-name> · <active|paused|proposed>[ · fork <decision-id>]

- **<id>** · YYYY-MM-DD · <decision in one line> · <in force|paused|proposed|rejected>
    why: <reason 1> · <reason 2>
    assumes: <assumption> (<tested|untested|challenged>) · ...
    not chosen: <alternative> · <alternative>

## Findings

- **<id>** · YYYY-MM-DD · <high|medium|low> · targets <decision-id> — <one-line claim>
    evidence: <link> · <link>

## Review log

- YYYY-MM-DD · Challenger · reviewed — <n> findings, <n> quiet checks
```

## Rules

1. **IDs are permanent.** `d1, d2, …` on the main path; anything short and unique for the rest. Never reuse an id.
2. **States** — path: `active`, `paused`, `proposed`; decision: `in force`, `paused`, `proposed`, `rejected`; assumption: `tested`, `untested`, `challenged`.
3. **A fork is a path heading**: `### audit-first · proposed · fork d2` starts at decision `d2` (without `fork`, a path starts at the intent).
4. **Append-only.** Never rewrite a past decision. Add a new decision or a new branch, change the old state, add to the Review log.
5. **One screen per path.** The body is for people — keep it short; evidence and debate live in Findings or a linked note.
6. **Agents edit through this schema**, then update `reviewed` / `review_by` and the Review log.
