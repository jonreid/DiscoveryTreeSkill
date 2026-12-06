# Side Notes

A side note is a free-floating box not connected to tree: reminders, open questions, or context that isn't a task. Add one only when user requests it.

## List

Read-only: report id and label of each `notes`-classed node.

## Add

If user gave no note text, ask "What should the side note say?" and wait for the answer. Note text always comes from user.

- Declare node with next unused id, e.g. `note-1["Check API rate limits"]`
- Apply `notes` class: `class note-1 notes`
- Place side notes after legend block and before `classDef` block
- Lay out per note count (below)

## Layout

- **1 note:** loose, anchored near a node with an invisible link: `parent-node ~~~ note-1`. No subgraph.
- **2+ notes:** every note goes in an invisible row subgraph, max 5 per row. Once a second note is added, move the first into a row and drop its anchor link: competing invisible links fight Mermaid's layout.

Row subgraph rules:
- `direction LR` and blank label, e.g. `subgraph note-row-1[" "]`
- Chain notes inside a row: `note-1 ~~~ note-2 ~~~ note-3`
- Chain rows top-to-bottom: `note-row-1 ~~~ note-row-2`
- Hide each row's border: `style note-row-1 fill:none,stroke:none`
- Close each subgraph with `end`

Example (6 notes → row of 5, then row of 1):

```
subgraph note-row-1[" "]
    direction LR
    note-1 ~~~ note-2 ~~~ note-3 ~~~ note-4 ~~~ note-5
end
subgraph note-row-2[" "]
    direction LR
    note-6
end
note-row-1 ~~~ note-row-2
style note-row-1 fill:none,stroke:none
style note-row-2 fill:none,stroke:none
```

## Edit

Change only the label text in node declaration (e.g. `note-1["New text"]`). Id and `class` line stay as they are.

## Remove

- Delete its node declaration and its `class note-N notes` line.
- Splice it out of `~~~` chain so remaining notes stay linked (removing `note-3` from `note-2 ~~~ note-3 ~~~ note-4` leaves `note-2 ~~~ note-4`).
- Keep ids stable: leave gaps, so diffs stay small.
- Re-balance: pull first note of each later row up to fill gap, so every row but the last holds 5. If one note remains, return it to loose anchored layout. Delete any empty subgraph with its `style` and chaining lines.
