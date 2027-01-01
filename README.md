# SiftReach for Gemini CLI

Native Gemini CLI extension for human-reviewed lead research and anti-spam cold outreach with [SiftReach](https://siftreach.com). Bundles the SiftReach workflow skill and connects directly to SiftReach's hosted OAuth 2.1 Remote Streamable HTTP MCP server (`https://app.siftreach.com/api/mcp`).

## Install

```bash
gemini extensions install https://github.com/siftreach/siftreach-gemini
```

After installing, restart Gemini CLI and authorize the connection via OAuth 2.1:

```text
/mcp auth siftreach
```

Verify installation with `gemini extensions list`, `gemini skills list`, and `gemini mcp list`.

## Direct MCP Alternative

```bash
gemini mcp add --transport http --scope user siftreach https://app.siftreach.com/api/mcp
# Inside Gemini CLI:
/mcp auth siftreach
```

## Stage-Only Safety Guarantees

- **Zero live sending:** No MCP tool can send SMTP emails. Every staged draft returns a direct `reviewUrl` inside SiftReach.
- **Zero hard deletes:** Segments, templates, leads, and Notebook rules are paused, retired, or archived rather than hard-deleted.
- **Zero mailbox credential exposure:** Encrypted SMTP/IMAP passwords are never accessible via MCP.

## Update & Remove

```bash
gemini extensions update siftreach-gemini
gemini extensions uninstall siftreach-gemini
```

## Links

- Official MCP distribution & setup: https://siftreach.com/mcp/
- Main MCP repository: https://github.com/siftreach/siftreach-mcp
- Security & EU hosting: https://siftreach.com/security/
- Privacy policy: https://siftreach.com/privacy/
- Support: https://siftreach.com/contact/
