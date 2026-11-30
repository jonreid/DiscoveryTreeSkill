# Discovery Tree Skill

This is a coding agent skill for Discovery Tree task management.

Discovery Trees are a lightweight way to visualize work and track it, creating an “information radiator” of shared context.

Originally created as physical sticky notes on a whiteboard, they also work well on virtual whiteboards. But neither physical sticky notes nor virtual ones work well with coding agents.

This skill represents the tree as a Mermaid diagram. The diagram is embedded in a Markdown file for easy display in [Typora](https://typora.io), a Markdown editor that supports Mermaid. You may have a different tool to render Mermaid diagrams locally, such as a VSCode plugin or JetBrains plugin.

## Example

Here’s an example of a Discovery Tree. Observe how simple it is to understand.

Also note that we don’t need to do a complete breakdown of subtasks we haven’t started. “It is in the doing of the work that we discover the work that we must do.” (Woody Zuill)

### Rendered in Chat

```
  To-Do App

  Legend: 🟡 To do  🔶 In progress  ✅ Completed  🔴 Blocked  🟣 Punt  🔵 Notes

  Add a Task
  ├── ✅ Task input UI
  │   ├── ✅ Type task name
  │   ├── ✅ Tap add button
  │   └── ✅ See field clear
  ├── 🔶 Validate input
  │   ├── ✅ Show error on empty
  │   ├── 🔶 Disable add button
  │   └── 🟡 Trim whitespace
  ├── 🟡 Save task
  └── 🟡 Show in list

  🔵 API not ready yet — using local storage for now
```

### Rendered in Mermaid

![Example of "Add a Task" in To-Do App project](example.webp)

## Learn More Here

- [Product Mapping and Discovery Trees](https://www.fastagile.io/method/product-mapping-and-discovery-trees) from FAST agile
- [Working with Discovery Trees](https://www.industriallogic.com/blog/discovery-trees/) by Steve Kuo

## Installation

Using the [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, and other agents:

```
npx skills add jonreid/DiscoveryTreeSkill
```

This installs into your current project. Add `-g` to make it available across all projects.

Or clone this repo and symlink the skill into your agent’s skills folder. For Claude Code:

```
git clone https://github.com/jonreid/DiscoveryTreeSkill.git
ln -s "$PWD/DiscoveryTreeSkill/skills/discovery-tree" ~/.claude/skills/discovery-tree
```

Update with `git pull`.

## STARTER_CHARACTER

This skill defines a `STARTER_CHARACTER = [emoji]` at the top. On every reply, it shows that your AI tool is still following the skill’s instructions.

To activate this, add the following to your global AGENTS.md or CLAUDE.md:
```
Always start replies with STARTER_CHARACTER + space (default: 🍀). Stack other markers after it, never replace it:
- Running skill's STARTER_CHARACTER: from invocation through the reply reporting its task done
```

Pick any default emoji you like — it confirms your tool is reading your ground rules. When a skill activates, its emoji appears after the default starter character until it’s done using that skill.

Without this line in your global AGENTS.md or CLAUDE.md, you lose that ongoing sign that your agent is still following the skill.

## See Also

- [TDD Skill](https://github.com/jonreid/TDDSkill): Keep your agent from jumping straight to code. It plans the test order, predicts each failure, and moves through red, green, and refactor in small steps, stopping when something surprises it.

## About the Author

Jon Reid is the author of _[iOS Unit Testing by Example](https://iosunittestingbyexample.com)._  
Find more at [Quality Coding](https://qualitycoding.org).

[![Bluesky](https://img.shields.io/bluesky/followers/qualitycoding.org)](https://bsky.app/profile/qualitycoding.org)
[![Mastodon](https://img.shields.io/mastodon/follow/109765011064804734?domain=https%3A%2F%2Fiosdev.space)](https://iosdev.space/@qcoding)
[![GitHub](https://img.shields.io/github/stars/jonreid)](https://github.com/jonreid)
