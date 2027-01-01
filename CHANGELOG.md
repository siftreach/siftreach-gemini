# Changelog

## 1.0.1

- Updated bundled workflow skill (`skills/siftreach/SKILL.md`) with batched MCP write guidance (`upsert_leads` inline drafts, `stage_lead_draft` `drafts: [...]`, `update_or_archive_lead` `updates: [...]`, `log_lead_note` `notes: [...]`, `mark_direct_outreach_done` `items: [...]`, `save_notebook_rule` `rules: [...]`) and benchmark pre-checks to minimize repeated approval prompts.
- Added direct link to the public Security, EU Hosting & GDPR architecture page (`https://siftreach.com/security/`).

## 1.0.0

- Initial release of the SiftReach extension for Gemini CLI.
- Bundles the SiftReach stage-only outreach workflow skill (`skills/siftreach/SKILL.md`) and connects to the hosted Remote Streamable HTTP MCP server at `https://app.siftreach.com/api/mcp` via `httpUrl`.
