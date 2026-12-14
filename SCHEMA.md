# training-plan/1

The app shows any JSON file in this format. [template.json](template.json) is a small example.

## Top level
| Field | Required | Notes |
|---|---|---|
| `schema` | yes | `"training-plan/1"` |
| `meta` | yes | see below |
| `weeks` | yes | array in order; week 1 is the first. Each week is 7 days from `meta.startDate` |
| `phases` | no | `[{name, weeks:[first,last]}]`, 1-based inclusive |
| `kinds` | no | `{kind: "Label"}`, shown under an item's title |
| `restText` | no | text for days with no items, keyed `"0"`-`"6"` plus `"default"` (default `Rest`) |
| `guide` | no | `{sections:[{title, blocks}]}`; adds a Guide tab |

## meta
`id` (required; letters, digits, `-`, `_`; progress is saved under it), `title` (required),
`subtitle`, `startDate` (required, `YYYY-MM-DD`, first day of week 1),
`eventDate` (`YYYY-MM-DD`), `eventName`, `unit` (default `mi`).

## week
`note` (shown at the top), `restText` (overrides the plan-level map), `items` (required).

## item
| Field | Required | Notes |
|---|---|---|
| `id` | yes | unique in the plan and never changed once you log progress |
| `day` | yes | 0-6, offset from the week's first day |
| `title` | yes | |
| `kind` | no | key into `kinds` |
| `detail` | no | one line |
| `distance` | no | planned, in `meta.unit`; enables the actual-distance field and weekly totals |
| `estimated` | no | `true` shows the distance as approximate (`~`) |
| `checklist` | no | strings shown when the item is opened |
| `highlight` | no | key session shown on the Plan tab (default: longest distance) |

## guide blocks
Text supports `**bold**`. `{type:"text", text}`, `{type:"list", items:[...]}`,
`{type:"table", columns:[...], rows:[[...]]}`.

## Progress
Stored in the browser, not in the plan: `tp-plan` (the plan), `tp-log-<meta.id>`
(`{itemId: {done, mi, note}}`). "Back up" on the Data tab exports both.
