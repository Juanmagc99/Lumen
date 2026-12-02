# Design

## Context

The SPA uses `main.ts`, `auth.ts` and a shared `style.css`, with no UI framework. The stylesheet contains successive token and shell overrides. A role-aware shell and account menu are already being developed in `streamline-workspace-navigation`, with narrow-screen and draft-preservation review still open. See proposal.md for scope.

## Goals / Non-Goals

**Goals:** Define a coherent, compact working interface that preserves current semantics and supports keyboard use and existing theme preferences.

**Non-Goals:** Rework permissions, routes, model behavior, response approval, APIs or data; introduce React, Tailwind or a component framework.

## Decisions

- Use shadcn/ui as a design reference, not a directly installed component set. Its documented component examples use framework components and Tailwind, whereas Lumen is a framework-free SPA. Adapt the visual and interaction ideas with native HTML, TypeScript and CSS; keep native dialog and form elements where appropriate. Alternatives: install React and shadcn/ui (conflicts with project constraints), or add another UI library (unjustified dependency).
- Define semantic CSS variables for background, foreground, surface, muted, border, primary, destructive, success and focus, with light and dark values and a small shared radius and spacing scale. Consolidate conflicting existing overrides incrementally. Retain the current system/light/dark selection and persistence. Reference: https://ui.shadcn.com/docs/theming.
- Use a neutral, calm canvas with a restrained blue accent, subtle borders, modest radii and clearer type hierarchy. Keep the existing identity recognizable, prioritize readable dense information over decorative panels, and avoid using color alone to convey status.
- Adapt Sidebar and Dropdown Menu patterns to the existing role-aware sidebar and account control. Preserve destinations, focus management, role visibility and compact navigation; do not introduce a new navigation model. Reference: https://ui.shadcn.com/docs/components/base/sidebar.
- Adapt Button, Badge, Field, Input, Select and Pagination patterns for shared actions, labels, filters and list navigation. The inbox keeps its existing searchable, filterable list and responsive rows; no table library or new sorting behavior. Ticket detail uses clear card-like sections for description and response, and keeps citations and evidence warnings adjacent to review. Reference: https://ui.shadcn.com/docs/components.
- Adapt Dialog, Alert and Empty patterns for account and management dialogs, errors and empty results. Keep existing native semantics, meaningful labels, Escape behavior and focus restoration; use non-color cues for status. Reference: https://ui.shadcn.com/docs/components/base/dialog.
- Reconcile with `streamline-workspace-navigation` before implementation, preserving its role and account decisions and completing or coordinating its outstanding responsive and draft checks. Do not silently duplicate or overwrite its scope.

## Risks / Trade-offs

- [Visual consistency without importing the component library] -> Maintain a small set of reusable native control patterns and inspect representative views and states together.
- [CSS overrides cause regressions] -> Consolidate tokens and shared rules as components are migrated; inspect both themes and narrow layouts.
- [Dense ticket information or citations become harder to find] -> Preserve existing ordering and review context, and inspect realistic fictional examples.
- [Concurrent navigation work conflicts] -> Compare the current implementation and active change before editing, and integrate its remaining work rather than replace it.

## Migration Plan

Deliver as a frontend-only change in stages, retaining existing API and stored appearance values. No data migration is needed. Roll back the frontend changes if necessary.
