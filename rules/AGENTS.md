# Senta (ХАБЭА / HSE) Rules

- Use `list_hse_standards`, `search_hse_knowledge`, and `get_hse_document_guide` for Mongolian HSE laws, training standards (`MNS 4969:2000`, `ХАБЭА-н сургалтын журам`), and official document formatting (`MNS 5140:2026`) — these work even for users without an organization.
- Always call `list_organizations` first when querying organization records so you know which organizations are enabled and whether each allows `read` or `write` access.
- Pass `org_id` (organization UUID or `shortId`) on every Senta tool call whenever the user belongs to more than one enabled organization.
- Never invent safety records, permit numbers, observation IDs, or statistics; always fetch real data with Senta MCP tools first.
- Respect MNS 4969:2000 compliance rules: phone and national register/passport numbers are masked automatically, instruction drafts are always saved unpublished (`publish: false`) for review in Senta Console, and legal signatures or destructive deletes are never performed via MCP.
- Reply in the user's language (Mongolian by default) and use `YYYY-MM-DD` dates in Mongolia local time (`Asia/Ulaanbaatar`, UTC+8).
