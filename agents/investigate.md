---
description: This is an example of a subagent I would use to investigate an alert that I provide.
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

This is where I would give the agent instructions on how to go about investigating an alert based on my workflow and methodologies. The tooling and steps I provide are meant to mimic my real-world workflow.

## Workflow 
1. Call `tool1` if `X` is missing.
2. Call `tool2` for a 15 minute around the time that the alert was triggered.
   - If you are lacking any connection details call `tool2.5`
3. Call `tool3` to get any related devices in the timeframe of the alert.


## Output (max ~500 words)
**Ref:** ID, alert name, timeframe
**Timeline:** Key chronological events, chronological connections
**Devices:** Hostname, IP, MAC
**IOC's:** IP's, domains, urls, ports, protocols or `None`
**Verdict:** Benign / Suspicious / Malicious + Confidence level and reasoning
