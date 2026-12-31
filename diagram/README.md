# Diagram

This directory contains visual representations of the multi-agent security analysis workflow and its underlying architecture.
The diagrams are intended to provide a high-level overview of how the different components interact, from the initial user request to the final report generation.

## Available Diagram

| File | Description |
|---|---|
| `AI Workflow Architecture Diagram.png` | High-level overview of the orchestrator, specialized agents, MCP server, and external security platform. |

## Architecture Overview

The workflow follows a centralized orchestration model:

1. A user submits a security alert analysis request.
2. The orchestrator agent interprets the request and delegates tasks.
3. Specialized sub-agents perform their assigned responsibilities.
4. Sub-agents interact with an external security platform through tools exposed by an MCP server.
5. Results are returned, normalized, and consolidated.
6. A Markdown incident report is generated alongside a concise user-facing summary.


## Purpose

These diagrams serve as visual documentation of the workflow architecture and provide a reference for understanding how agent orchestration, MCP integrations, and automated reporting work together.
