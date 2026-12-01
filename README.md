# IndoJuris for Claude

IndoJuris brings Indonesian legal research to Claude. It connects Claude to the IndoJuris corpus of Indonesian legislation (national and indexed regional instruments) and Constitutional Court (MK) decisions so Claude can find statutes, regulations and Pasal, trace amendments, revocations and implementing regulations, and open the official PDF pages to verify exact wording.

## What this plugin contains

| Component | Purpose |
| --- | --- |
| `.mcp.json` | Registers the remote IndoJuris MCP server at `https://indojuris.id/claudemcp` (Streamable HTTP). |
| `skills/indonesian-legal-research` | A research workflow skill that tells Claude how to frame Indonesian legal issues, use the IndoJuris tools, check currentness and verify wording against official pages. |
| `assets/` | Plugin icon and logo. |

The plugin contains no executable code, hooks or local servers. It does not change Claude permissions or settings.

## Requirements

An IndoJuris account (create one at https://indojuris.id/signup). The first time a tool is used, Claude opens the IndoJuris sign-in page; approve access to connect. Usage counts toward your IndoJuris plan's fair-use limits.

## Install

In Claude Code, add this repository as a marketplace and install the plugin:

```
/plugin marketplace add digitranslu/indojuris-claude-plugin
/plugin install indojuris@indojuris
```

Or in one step on Claude Code 2.1.275 or later:

```
/plugin install indojuris --marketplace digitranslu/indojuris-claude-plugin
```

Or connect the server directly without the plugin:

```
claude mcp add --transport http indojuris https://indojuris.id/claudemcp
```

Then run `/mcp` and choose **Authenticate** for `indojuris`.

## Tools

Search and reading tools are read-only: `hybrid_search_regulations`, `search_regulations`, `get_regulation_overview`, `list_regulation_units`, `get_article`, `render_authoritative_pages`, `get_regulation_relations`, `find_implementing_provisions`, `search_secondary_materials`, `search_government_legal_sources`, `search_legal_web`, `fetch_legal_web_source`, `get_legal_research_protocol`, `get_research_task`, `find_recent_research_tasks`, `build_research_brief`, `verify_answer_citations`, `get_workspace_document`, `get_output_template`.

Tools that write to your IndoJuris account: `create_research_task`, `run_research_task`, `continue_research_task` (saved research tasks, kept for seven days) and `submit_issue_report` (sends a support report when you ask).

Full documentation: https://indojuris.id/claude

## Data handling

The plugin sends only tool arguments (search queries, citations, research issues, document or template names) to `https://indojuris.id`, operated by Digital Transformation Luxembourg Sarl-s. It does not read Claude conversation history, memory or local files. `render_authoritative_pages` and `fetch_legal_web_source` fetch official or public legal sources on the IndoJuris server. Privacy policy: https://indojuris.id/en/privacy. Terms: https://indojuris.id/en/terms.

## Limitations

IndoJuris is a research tool, not legal advice. Indexed text may contain OCR artifacts; use the official page images for exact wording. Ordinary-court and Supreme Court case law is not indexed. Have a qualified legal professional review work used for a specific matter.

## Support

https://indojuris.id/app?view=guide - contact@digitrans.lu
