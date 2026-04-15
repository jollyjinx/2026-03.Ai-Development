---
name: example-jira-tickets
description: >-
  Applies Jira ticket defaults for Mobile and DEMO (summary format, components,
  epics, custom fields). Use when creating or editing Jira tickets, Mobile work,
  DEMO project, or when the user mentions Jira fields like Change Category,
  Effort Category, Epic Link, or Release Note Summary.
---

# Jira ticket defaults (Mobile / DEMO)

Do not create minimal tickets. Set the summary, component, epic, and required custom fields correctly.

## Summary and component

- Format the Jira summary as `<Area>: <short title>`.
- Allowed area prefixes: `iOS`, `Android`, `Buildsystem`.
- Set **Component/s** to the same area as the summary prefix (`iOS`, `Android`, or `Buildsystem`).

## Required fields

- Always set **Change Category** and **Effort Category**.
- Always set **Epic Link** to the matching `Mobile ...` epic. Prefer the most specific epic; if unclear, search available Mobile epics and ask before creating the ticket.
- Always set **Release Note Summary**:
  - Customer-facing: short customer-facing text.
  - Internal-only: `N/A`.
- For normal **Bug** tickets, set **Story Points** to `3` unless the user requests a different estimate.

## Jira field IDs

| Field | ID |
|-------|-----|
| Change Category | `customfield_90001` |
| Effort Category | `customfield_90002` |
| Epic Link | `customfield_90003` |
| Release Note Summary | `customfield_90004` |
| Story Points | `customfield_90005` |

## Effort Category selection

| Situation | Default |
|-----------|---------|
| Bug fixes, internal maintenance | `Maintenance` |
| New user-facing features | `Feature Development` |
| Cleanup, modernization, tech debt | `Refactoring/TechDebt` |
| Redoing previously delivered work | `Rework` |

- If **Change Category** is not obvious, check the target project’s allowed values and ask—do not guess.
- Before creating Mobile tickets in **DEMO**, confirm component and epic when anything is ambiguous.
