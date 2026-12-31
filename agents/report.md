---
description: This is an example of a subagent I would use to generate a report given findings from an investigation.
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

This is where I would specify how I want the information formatted and how to deal with information that may be missing from the investigation. I would also specify that it does not have access to any tools of any kind.

## Output Format (Concise)
**Executive Summary:** 2-3 sentence summary of the alert.
**Findings:**
- Device info
- Timeline of events
- IOCS
- etc
**Assessment:** 1-3 sentence explanation of the verdict.
**Remediation Steps:** Prioritized actions in response to alert
