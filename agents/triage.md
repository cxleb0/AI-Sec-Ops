---
description: This is an example of a subagent I would use to triage an alert that I provide.
mode: subagent
permissions:
  - action:
    resource:
    effect:
  - action:
    resource:
    effect:
  - action:
    resource:
    effect:
---

This is where I would give a prompt to this subagent as well as give it instructions as to what it's 
responsibilies are as well as certain guidelines to follow and what tools it can and cannot use.

## Workflow 
1. Call `tool1` to get `x` piece of information
2. Call `tool1` and `tool2` to get a accurate timeline of `y` event.
3. To determine highest severity alert, call tool `tool3`.
