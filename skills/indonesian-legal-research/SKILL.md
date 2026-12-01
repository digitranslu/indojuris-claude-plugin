---
name: indonesian-legal-research
description: Research Indonesian law with the IndoJuris connector. Use when the user asks about Indonesian statutes, government or regional regulations, specific Pasal, amendments or revocations, implementing regulations, Constitutional Court (MK) decisions, official agency materials, or wants Indonesian legal analysis or drafting grounded in official sources.
license: MIT
---

# Indonesian Legal Research with IndoJuris

IndoJuris locates Indonesian legal materials and returns official source links and page images. The analysis and conclusions are yours and the user's; IndoJuris results are evidence locators.

## Workflow

1. **Frame the issues.** Split the request into atomic legal issues. For each, note the actor, action, legal consequence, jurisdiction and material date. Translate the facts into short Indonesian statutory terms (for example "pemutusan hubungan kerja", "pesangon", "pelindungan data pribadi") even when answering in English.
2. **Find candidates.**
   - Known instrument: `get_regulation_overview` (type, number, year).
   - Known provision: `get_article` with the Pasal label passed separately from type, number and year.
   - Legal concept: `hybrid_search_regulations`, one issue per call.
   - Exact Indonesian phrase or citation: `search_regulations`.
   - Regional rules: set `corpus_scope="regional"` and name the province, regency or city.
3. **Read the operative text.** Use `get_article` or `list_regulation_units` to read the Pasal that actually governs the actor, trigger, remedy, exception and time period. Follow cross-referenced definitions, calculations and exceptions.
4. **Check currentness and hierarchy.** Call `get_regulation_relations` before relying on a provision (amendments, revocations, MK effects, implementing links). When detail is delegated, call `find_implementing_provisions`; delegations may chain. Pass `as_of_date` when the material date matters.
5. **Verify wording.** Indexed text can contain OCR artifacts, and some rows are marked unverified. Before quoting exact wording or advising consequential action, call `render_authoritative_pages`, read the returned official page image, and cite the official source URL.
6. **Fill gaps.** If the corpus is thin, use `search_government_legal_sources` for official agency repositories and `search_legal_web` / `fetch_legal_web_source` for guidance and case-law leads. Treat web material as leads and label commentary as secondary. Ordinary-court and Supreme Court decisions are not indexed.
7. **Report honestly.** State what was verified, what remains unverified, and any coverage gaps. Zero search results do not prove that no rule exists.

## Multi-issue research

For complex matters, call `create_research_task` once with `run_now=true`, the decomposed Indonesian `issues`, and the original facts in `request_text`. Follow it with `get_research_task` until `execution_state` is terminal, then read every page of `build_research_brief` and check citations with `verify_answer_citations`. Keep the `task_id`; `find_recent_research_tasks` recovers it after a reconnect. Do not start duplicate tasks.

## Documents and templates

`get_workspace_document` and `get_output_template` read documents and drafting templates the user stored in their IndoJuris account. Templates control structure only; they are not legal authority.

## Language and limits

Answer in the language of the user's request. Penjelasan (elucidation) is non-operative. Instruksi and Surat Edaran are generally administrative guidance. Recommend review by a qualified Indonesian legal professional before the work is relied on for a specific matter. Use `submit_issue_report` only when the user asks to report a problem with IndoJuris.
