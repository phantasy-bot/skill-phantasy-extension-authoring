---
name: phantasy-extension-authoring
version: 0.1.0
description: "Phantasy extension authoring guide for choosing and scaffolding plugins, skills, themes, and workflows with the correct workspace taxonomy."
metadata:
  workspace: operations
  extensionKind: behavior
  openclaw:
    category: development
  agent:
    triggers:
      - "create plugin"
      - "create skill"
      - "create theme"
      - "create workflow"
      - "phantasy extension"
      - "scaffold extension"
---

# Phantasy Extension Authoring

Use this skill when the task is to create or update a Phantasy extension surface.

## Choose The Right Surface

- Build a `plugin` when you need runtime hooks, tools, integrations, or executable capability boundaries.
- Build a `skill` when you need reusable instructions or workflow guidance for the agent without new runtime code.
- Build a `theme` when the change is site presentation or website delivery.
- Build a `workflow` when the output is a reusable automation graph in `.workflow.json`.

## Preferred Commands

```bash
phantasy create plugin my-plugin --workspace operations --kind capability
phantasy create skill my-skill --workspace character --kind behavior
phantasy create theme my-theme
phantasy create workflow review-loop --template approval-loop
```

## Taxonomy Rules

- Every first-party extension must declare an owning workspace: `character`, `site`, `business`, `automations`, or `operations`.
- Use `capability` or `integration` for plugins, `presentation` for themes, `behavior` for skills, and `automation` for workflows unless there is a strong reason otherwise.
- Prefer workspace-owned directories over transport-specific dumping grounds.

## Editing Guidance

1. Start from the scaffold instead of copying ad hoc files.
2. Keep the initial template lean; add scripts, references, or assets only when the extension genuinely needs them.
3. Preserve explicit local developer power in dedicated developer paths instead of silently enabling privileged tools for beginner product shapes.
