# Repository guidance

- Read [workspace guidance](../../../AGENTS.md) for shared rules.
- Prefer local `workspace_search` (Meilisearch) for docs and `code_search` (cs) for source. Use `rg` for exact or missed matches.
- Make outbound internet requests only when explicitly asked. Use Tavily for web research, then direct requests if needed.
