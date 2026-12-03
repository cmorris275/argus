# Argus

Argus is a Codex desktop plugin for Figma Marketing reporting and analysis. It
packages ten reusable skills, their Snowflake SQL templates, expansion goals,
and Figma formatting references. Live queries require the user's authorized
Snowflake connection; installing Argus does not grant database access.

## Repository layout

```text
.agents/plugins/marketplace.json   Repo marketplace: argus-local
plugins/argus/
  plugin.json                     Plugin identity and desktop display metadata
  skills/                         Analysis workflows, SQL, and supporting data
  formatting-guidelines/          Visual, component, voice, and QA references
raw-data/                         Local extracts, ignored by Git
requirements.txt                  Optional local Python analysis dependencies
```

The former `analysis-and-reporting/` directory is now `plugins/argus/skills/`.
The former `formatting-guidelines/` directory is now bundled inside the plugin.
Sibling skill links and SQL paths keep the same relative layout. Update any
personal shortcuts that point to the old paths.

## Install in the desktop app

1. Open this repository as a project in Codex desktop.
2. Restart the desktop app so it discovers `.agents/plugins/marketplace.json`.
3. Open the Plugins Directory, choose **Argus local**, and install **Argus**.
4. Start a new conversation with Argus enabled. Try: "Use Argus to analyze MQL
   performance for October 2026."
5. Use an authorized Snowflake connector or approved connection when prompted
   for live data. For a packaging-only check, ask: "Use Argus to explain the
   SAO and PG pacing definitions without running a query."

If the marketplace is not listed, register the repository with the Codex CLI,
then restart the desktop app:

```bash
cd /path/to/argus
codex plugin marketplace add .
```

Argus is a skills-only plugin. It has no bundled MCP server, credentials,
installation scripts, or automatic dependency installation. Python packages in
`requirements.txt` are optional for local analysis, not required to discover the
plugin. Outputs belong in the user's working project, typically `raw-data/`,
rather than in the installed plugin cache.

## Available workflows

| Skill | Purpose |
| --- | --- |
| `campaign-member-analysis` | Campaign membership and response detail |
| `campaign-summary` | Campaign performance summaries |
| `mql-analysis` | MQL activity and outcomes |
| `sao-and-pg-analysis` | Opportunity and pipeline generation analysis |
| `sao-and-pg-pacing` | SAO and pipeline pacing against goals |
| `expansion-attribution` | Marketing expansion attribution |
| `expansion-pacing` | Expansion actuals against bundled daily goals |
| `renewal-opportunity-analysis` | Renewal opportunity analysis |
| `weave-mql-analysis` | Weave MQL analysis |
| `weave-sao-and-pg` | Weave opportunities and pipeline generation |

Formatting references are supporting files rather than a separate discoverable
skill. Ask Argus to read `formatting-guidelines/README.md` relative to its plugin
root when those standards apply to a deliverable.

## Maintain and share

The source of truth for all ten reporting skills is
`figma/marketing-os`, under `plugins/marketing-os/skills/<name>/`.
Make shared changes there, then synchronize each complete skill folder into
this repository's `plugins/argus/skills/<name>/`, including SQL and supporting
references/data. The 2026-12-02 parity refresh used MarketingOS commit
`7c0508c7dc500f017caf1583725c3033ad813298`; all ten skill folders match that source.
Formatting guidelines remain maintained separately in this repository.

Keep cross-skill links relative. Keep secrets and extracts outside
`plugins/argus/`, since that directory is the installable bundle. The expansion
daily goals CSV is intentional bundled reference data.

After changing the plugin, restart the app to refresh the local install and test
in a new conversation. The app loads a cached installed copy, so verify that
your changed instructions appear there. If it still uses an older copy, reinstall
Argus from the local marketplace. Bump `plugins/argus/plugin.json`'s `version`
before distributing a new release.

Teammates can clone this repository and follow the same steps. For centralized
workspace distribution, a workspace admin can import the GitHub repository's
marketplace through **Admin > Plugins** and configure access. This repository
is prepared for that import; it has not been published by this change.

See OpenAI's [plugin packaging guide](https://developers.openai.com/plugins/build/plugins)
for marketplace and manifest requirements, and [GitHub import guidance](https://learn.chatgpt.com/docs/enterprise/plugin-management)
for managed workspace distribution.
