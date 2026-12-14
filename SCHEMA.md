# training-plan/1 schema

The tracker app renders any JSON file in this format. Plan content (this file) is kept
separate from progress (check-offs, actual distance, notes), which the app stores per
item id. `template.json` is a small example to start from (the app's "Download template" button gives the same file with dates filled in).

## Top level
| Field | Req | Notes |
|---|---|---|
| `schema` | yes | Must be `"training-plan/1"` |
| `meta` | yes | See below |
| `weeks` | yes | Array, in order. Week 1 is index 0. Each week is 7 days from `meta.startDate` |
| `categories` | no | `[{id, label}]` used for the "done" counts on Progress. Defaults to the categories found on items |
| `kinds` | no | Map of `kind` -> `{label, accent?, strong?}`. Controls the tag on each item (`accent` = pink tint, `strong` = solid pink) |
| `phases` | no | `[{name, short?, weeks:[first,last]}]`, 1-based inclusive week numbers |
| `restText` | no | Text for days with no items, keyed by day offset `"0"`-`"6"`, plus `"default"` |
| `counters` | no | `[{key, label, title?, summary?, note?, addLogged?}]` numeric trackers on Progress (e.g. shoe mileage). `addLogged` adds total logged distance to the number the user enters |
| `guide` | no | `{sections:[{title, blocks:[...]}]}` reference content for the Guide tab |

## meta
`id` (required, letters/digits/`-`/`_`; namespaces saved progress), `title` (required),
`subtitle`, `startDate` (required, `YYYY-MM-DD`, the first day of week 1),
`eventDate` (`YYYY-MM-DD`, drives the countdown), `eventName`,
`unit` (distance unit label, default `mi`), `highlightLabel` (prefix on the Full plan row, default `Key`).

## week
`note` (string shown at the top of the week), `restText` (per-week override of the plan-level map),
`items` (array, required).

## item (a workout or session)
| Field | Req | Notes |
|---|---|---|
| `id` | yes | Unique across the whole plan and stable forever: progress is saved against it. Letters, digits, `- _ . : @ + ~` |
| `day` | yes | Integer 0-6, offset from the week's first day |
| `title` | yes | Short name |
| `category` | no | Matches a `categories[].id` |
| `kind` | no | Matches a `kinds` key |
| `detail` | no | One line of instructions |
| `distance` | no | Planned distance in `meta.unit`. Items with a distance get an "actual distance" field and count toward weekly totals |
| `minutes` / `estimated` | no | When `estimated` is true the distance is shown as approximate (with minutes) |
| `checklist` | no | Array of strings shown when the item is opened |
| `highlight` | no | Marks the week's key session on the Full plan tab (otherwise the longest distance is used) |

## guide blocks
Text supports `**bold**`.
- `{type:"text", text}` paragraph; `{type:"note", text}` small muted text
- `{type:"list", items:[...]}`
- `{type:"columns", columns:[{title, items:[...]}]}`
- `{type:"table", columns:[...], rows:[[...]], highlightKey?}` rows may be highlighted from a saved setting
- `{type:"inputs", fields:[{key, label, placeholder?, options?:[...]}]}` saved settings. A field with `options` is a dropdown stored as the option index; `highlightKey` on a table highlights the row at that index

## Progress state (not part of the plan)
Per item id: `{done: bool, mi: "actual distance", note: "text"}`. Settings: `{key: value}` from
`inputs` fields and `counters`. They are stored in the browser's localStorage under `tp-log-<planId>` and `tp-set-<planId>`, and a plan is stored under `tp-plan`. "Download progress backup" exports the plan and progress together.
