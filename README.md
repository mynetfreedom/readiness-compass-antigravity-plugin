# Readiness Compass — Antigravity Plugin

[![mcptry](https://mcptry.com/badge/com.readinesscompass/mcp)](https://mcptry.com/servers/com.readinesscompass/mcp)

Connect your **Readiness Compass** workspace directly to Google Antigravity via the official **Remote MCP Server** (`https://app.readinesscompass.com/api/mcp`) with OAuth 2.1 (PKCE + Dynamic Client Registration).

## What's Included

- **Remote MCP Server (`readiness-compass-mcp`):** 14 read, write, and AI tools over Streamable HTTP (`2025-03-26`).
- **Change Readiness Skill (`readiness-compass`):** Guided workflows for portfolio risk scans, 1-page Steering Committee Go/Conditional-Go/Hold briefs, stakeholder & complexity reviews, and workshop-to-RAID/Change Impact logging.

## Requirements

- A **Readiness Compass** account on a **Business** or **Enterprise** workspace.
- Authenticate via one-click **OAuth 2.1** when prompted by Antigravity.

## Installation

### From Antigravity Marketplace
Search for **Readiness Compass** in the Antigravity Marketplace and click **Install**.

### Directly from GitHub (CLI)
```bash
agy plugin install https://github.com/mynetfreedom/readiness-compass-antigravity-plugin
```

## Available MCP Tools (14)

### Read-Only Tools
- `list_projects` — List transformation projects in the authorized workspace
- `get_project_command_center` — Unified project dossier (Wave 1–3 RCS, toolkit summaries, mitigation actions, saved AI report)
- `get_wave_results` — Suppression-safe (`n >= 5`) Wave 1, 2, and 3 RCS metrics and cohort rankings
- `get_complexity_assessment` — Complexity percentage, tier, 6 dimensions, recommended CM FTEs, indicative budget
- `list_change_impacts` — Change Impact Register with red flags, mitigations, expected outcomes, and 5 Why/RAID source badges
- `list_stakeholders` — Stakeholder Analysis with Mendelow quadrant placement and attitude distribution
- `list_raid_items` — Transformation RAID Log (Risks, Assumptions, Issues, Dependencies)
- `get_root_cause_analyses` — 5 Why Analyses (with corrective actions) and Fishbone (Ishikawa) diagrams
- `ask_rcs` — Grounded natural-language Q&A on Wave 1–3 RCS aggregates

### Write & AI Generation Tools
- `add_raid_item` — Log a RAID item (auto-syncs into Change Impact Register flagged as *Attention needed*)
- `add_change_impact` — Add a Change Impact entry with mitigation and Expected outcome
- `upsert_stakeholder_group` — Add or update a stakeholder group by name
- `add_five_why_analysis` — Log a 5 Why analysis (corrective actions auto-sync into Change Impact Register)
- `run_project_ai_insights` — Generate and persist an integrated Executive AI Insights report (1 AI credit)

## Documentation, Privacy & Support

- **Documentation:** https://readinesscompass.com/mcp-connector/
- **Privacy Policy:** https://readinesscompass.com/privacy-policy/
- **Terms of Use:** https://readinesscompass.com/terms-of-use/
- **Support:** support@readinesscompass.com

## License

MIT — see [LICENSE](./LICENSE).
