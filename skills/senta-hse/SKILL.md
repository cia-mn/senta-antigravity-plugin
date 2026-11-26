---
name: senta-hse
description: >-
  Query and manage workplace health & safety (ХАБЭА / HSE) records in Senta via
  the Senta remote MCP gateway (work permits, safety observations, inspections,
  instructions, projects, reference codes, and safe non-signing drafts). Use
  whenever the user asks about their Senta safety data or wants to report a
  hazard or draft a safety instruction.
---

# Senta ХАБЭА (HSE) Workflow

Senta exposes a unified multi-organization remote MCP gateway at `https://control.senta.mn/mcp`.

## 1. Organization-Free HSE Standards & Document Tools (Always Available)

Even when a user does **not** belong to any Senta organization, these 3 tools are always available:
- `list_hse_standards` — browse Mongolian HSE laws, training & briefing standards (`MNS 4969:2000`, `ХАБЭА-н сургалтын журам`), official document formatting standards (`MNS 5140:2026`), PPE, risk assessment, and HSE document templates (`standard`, `law`, `practice`, `senta`, `news`).
- `search_hse_knowledge` — keyword search across all Mongolian HSE standards, laws, and practice guides.
- `get_hse_document_guide` — read the full text of any standard or document guide by slug (e.g., `standard/mns-4969-2000`, `standard/mns-5140-2026`, `law/khabea-training-regulation`, `practice/hse-documents`).

When the user asks to draft an HSE document or training program (сургалтын хөтөлбөр, зааварчилгаа, тушаал, албан бичиг, акт, дүгнэлт, тайлан), fetch the relevant standard(s) first so the output conforms to MNS 4969:2000 and MNS 5140:2026.

## 2. Organization Discovery & Scoping

1. Call `list_organizations` first to discover the signed-in user's organizations, roles, and effective MCP access levels (`off`, `read`, or `write`).
2. Pass `org_id` (UUID or `shortId`) to organization tools. You may omit `org_id` only when the user has a single enabled organization.
3. If an organization returns an error saying MCP access is disabled or write access is not enabled, guide the user to update their per-organization toggle at `https://app.v2.senta.mn/account` (**AI / MCP хандалт**).

## 2. Read-Only Tools (Always Available When Enabled)

- **Work permits:** `list_permits` (filter by status/type/project/date), `get_permit`, `permit_metrics`
- **Safety observations (hazards):** `list_safety_observations`, `get_safety_observation`, `safety_observation_stats`
- **Inspections:** `list_inspections`, `get_inspection`
- **Instructions (зааварчилгаа):** `list_instructions`, `get_instruction`
- **Reference & org data:** `list_projects`, `list_reference_codes` (`ppe`, `hazards`, `safety-measures`, `observation-types`, `trades`), `list_users`, `list_work_types`

Start with `list_*` (with filters and a small `limit`) or `*_metrics`/`*_stats` for counts; call `get_*` only when you need full details.

## 3. Safe Non-Signing Write Tools (When `write` Is Enabled)

Only available when both the organization's admin ceiling and the user's `/account` setting allow `write`:

- `create_safety_observation` — report a new hazard (look up valid `projectId`, `observationTypeCode`, and `targetValue` first)
- `add_observation_comment` — post a discussion comment on a visible observation
- `create_instruction_draft` — create an **unpublished** (`publish: false`) instruction draft for review and publishing in Senta Console (requires officer/manager/admin role)

Never attempt or promise legal signing, permit approval/close-out, or record deletion over MCP.
