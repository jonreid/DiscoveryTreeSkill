# Side Notes

A side note is a box with no visible link to tree: reminders, open questions, or context that isn't a task. Add one only when user requests it.

Two kinds:
- **Task note:** about one task below root node
- **Free note:** about root node or no task

`a ~~~ b` is an invisible link that puts `b` one level below `a`. Notes use it as their **anchor**.

## List

Report id, label, and kind of each `notes`-classed node, plus task for each task note. Leave file unchanged.

## Add

Note text always comes from user. If user gave none, ask "What should the side note say?" and wait for the answer.

If user didn't say which task the note is about, ask "Which task is this note about, if any?" No task means free note.

- Declare node with next unused id, e.g. `note-1["Check API rate limits"]`, after legend block and before `classDef` block
- Apply `notes` class: `class note-1 notes`
- Anchor per kind (below)

## Task note

Anchor from the task's parent, so note lands on the task's level. Put the anchor right after the task's own edge line:

```
task-parent --> task-a["Task A"]
task-parent ~~~ note-1
```

Declaration order hints that note lands to the task's right; Mermaid may still move it.

When the task moves, move the anchor with it: re-anchor from the task's new parent, right after the task's new edge line.

## Free notes

- **1 free note:** anchor from root node, e.g. `root-node ~~~ note-1`
- **2+ free notes:** each free note sits in an invisible row subgraph, max 5 per row, linked only by row chains. When a second free note arrives, move the first into a row and delete its anchor: competing invisible links fight Mermaid's layout.

Row subgraph rules:
- `direction LR` and blank label, e.g. `subgraph note-row-1[" "]`
- Chain notes inside a row: `note-1 ~~~ note-2 ~~~ note-3`
- Chain rows top-to-bottom: `note-row-1 ~~~ note-row-2`
- Hide each row's border: `style note-row-1 fill:none,stroke:none`
- Close each subgraph with `end`

Example (6 free notes → row of 5, then row of 1):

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

Change label text in node declaration (e.g. `note-1["New text"]`). Id and `class` line stay as they are.

## Remove

- Delete its node declaration and its `class note-N notes` line.
- Task note: delete its anchor.
- Free note: splice it out of `~~~` chain so remaining notes stay linked (removing `note-3` from `note-2 ~~~ note-3 ~~~ note-4` leaves `note-2 ~~~ note-4`). Then re-balance: pull first note of each later row up to fill gap, so every row but the last holds 5. If one free note remains, return it to a root anchor. Delete any empty subgraph with its `style` and chaining lines.
- Keep ids stable: leave gaps, so diffs stay small.
