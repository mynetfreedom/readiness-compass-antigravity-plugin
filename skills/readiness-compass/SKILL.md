---
name: readiness-compass
description: Analyze organizational change readiness, query three-wave Readiness Compass Scores (RCS), inspect Complexity, Stakeholder, Change Impact, RAID, and Root Cause registers, log workshop findings, and draft executive Steering Committee briefs using the Readiness Compass Remote MCP Server.
---

# Readiness Compass

Use the `readiness-compass-mcp` server to help change leaders, PMOs, and transformation teams inspect workforce readiness data, diagnose blockers, update operational change registers, and produce executive go-live briefings.

## Authentication & Plan Requirements

- **Remote MCP Server:** `https://app.readinesscompass.com/api/mcp` (Streamable HTTP, OAuth 2.1 with PKCE + Dynamic Client Registration).
- **Eligible plans:** Business and Enterprise Readiness Compass workspaces. If a tool returns HTTP `403` (`upgradeRequired: true`), let the user know that Remote MCP access requires a Business or Enterprise workspace at `https://app.readinesscompass.com/workspace/subscription`.

## Core Workflows

### 1. Portfolio Risk Scan
1. Call `list_projects` to enumerate all transformation projects in the workspace.
2. For active projects, call `get_project_command_center` to pull Wave 1–3 RCS headline scores, Complexity tier, red-flag Change Impacts, and Critical RAID items.
3. Rank initiatives by go-live proximity, lowest Core/Day-1 RCS, and unresolved high-severity risks.

### 2. Steering Committee Go / Conditional Go / Hold Brief
1. Call `list_projects` (if `projectId` is not already known).
2. Call `get_project_command_center`, `get_wave_results`, `list_change_impacts`, and `list_raid_items` for the target project.
3. Produce a concise 1-page Steering Committee Brief covering:
   - **Recommended Decision:** Go / Conditional Go / Hold (explicitly grounded in Wave RCS scores and open critical blockers — scores support a go-live decision; never claim they guarantee outcomes).
   - **Readiness Trajectory:** Wave 1 (Baseline) → Wave 2 (Pre-Go-Live) → Wave 3 (Stabilization) Core RCS, Stage RCS, Overall RCS, and Day-1 Preparedness.
   - **Top Red-Flag Impacts & Critical RAID Items:** Including owners, mitigations, and Expected outcomes.
   - **Next 7-Day Executive Actions.**

### 3. Stakeholder & Complexity Deep Dive
- Call `get_complexity_assessment` for overall percentage, tier, 6 dimension scores, recommended CM FTEs, and indicative budget.
- Call `list_stakeholders` for Mendelow quadrant placement, attitude distribution, and biggest blocker risk.
- Highlight high-influence opposed or undecided groups that need direct sponsor engagement.

### 4. Logging Workshop Notes & Root-Cause Findings (Write Tools)
- Confirm the target `projectId` (and confirm intent before writing if the user's request is exploratory).
- Use `add_raid_item` to log Risks, Assumptions, Issues, or Dependencies — note that new RAID items automatically transfer into the project's **Change Impact Register** flagged as **Attention needed**.
- Use `add_change_impact` to add operational change impacts — always include a concrete `mitigation` and `expectedOutcome` whenever available.
- Use `upsert_stakeholder_group` to add or update stakeholder groups by name.
- Use `add_five_why_analysis` to record structured 5 Why investigations — corrective actions automatically sync into the **Change Impact Register**.

### 5. Grounded AI Synthesis
- Use `ask_rcs` for natural-language questions about Wave 1–3 RCS results grounded strictly in suppression-safe aggregates.
- Use `run_project_ai_insights` only when the user explicitly wants to generate and persist a fresh cross-tool Executive AI report (note that it deducts 1 monthly AI credit).

## Privacy & Safety Guardrails

- **Strict anonymity (`n >= 5`):** Readiness Compass suppresses any survey cohort with fewer than 5 respondents. Never attempt to infer or reconstruct individual responses.
- **No destructive mutations:** All write tools are additive or idempotent upserts; none delete projects or historical wave data.
- **Documentation & Support:** `https://readinesscompass.com/mcp-connector/` | `support@readinesscompass.com`.
