---
name: agent-ready-check
description: "Check whether an AI agent can operate a software product: official MCP server with write actions, monthly payment, online signup. Use when someone asks if Claude or another agent can work with a tool, or which tools of a category are ready for agents."
---

# Agent-ready check

1. For a named product call `check_product`. For several products call it once for each.
2. For "which tools" questions call `list_categories`, choose the category, then `find_agent_ready`.
3. Answer in a table: product, agent can make changes, monthly payment, start online. Put the detail and the source under the table.
4. If a product misses a check, say which one and what the user can do about it, for example ask the vendor or choose another product from the same category.

## Rules for every answer

- Use only what the connector returns. Never fill a gap from memory.
- Put the source link and the check date beside each price or claim.
- "not found" means that no public page says so. Write "we found no public page", never "it does not have this".
- "not checked" means that nobody looked. Say so.
- The desk score comes from public pages, not from tests. Say this once if you use it.
- End with the page link from the result, so the user can share or check it.
