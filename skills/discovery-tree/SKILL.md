---
name: discovery-tree
description: Visualizes tasks as a Discovery Tree. Use when planning or tracking multi-step work, or breaking a task into subtasks.
license: MIT
metadata:
  author: Jon Reid
  version: "1.3-beta"
---

# Discovery Tree

STARTER_CHARACTER = 🌲

Tree lives in `discovery-tree.md` as a Mermaid graph. Each task is a node; subtasks are its children.

## Rules

- **Root node** (class `parent-task`) holds parent task. Its label, id, and class stay as created; it never takes a state class.
- Task states are classes: `todo`, `in-progress`, `completed`, `blocked`, `punt`.
- Order sibling tasks left-to-right in work order.
- Keep each task node's id in sync with its label.
- Display tree again after every change to the file.

## Steps

### Step 1: Open File

Open `discovery-tree.md`.

If it doesn't exist, create it:
- Ask user: "What is the project title?"
- Then ask user: "What is the parent task?"
- Use template in `references/template-discovery-tree.md`, replacing `Project Title` with project title, and `parent-node` and `Parent Task` with parent task

### Step 2: Display

Display tree to user as ASCII using box-drawing characters, with state as emoji:

- Project title in bold
- Then legend line: `Legend: 🟡 To do  🔶 In progress  ✅ Completed  🔴 Blocked  🟣 Punt  🔵 Notes`
- Then tree, with root node as plain text

### Step 3: Review

Ask user to review tree: any new tasks to add? Done when user's additions are written to file as `todo` nodes.

### Step 4: Pick Next Task

Find next `todo` task, leftmost first. Ask user to confirm. If declined, user picks task.

Mark it `in-progress`, along with every ancestor below root node.

### Step 5: Complete

When user confirms task is done:
- Mark it `completed`
- Ask user: "Any new tasks to add next to this one?"
- If none, climb toward root node: while every sibling is `completed` and parent is below root node, mark parent `completed`
- Loop back to Step 3

## Side Notes

To add, list, edit, or remove side notes: read `references/side-notes.md`.
