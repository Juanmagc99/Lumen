# Proposal

## Why

Lumen has accumulated multiple layers of visual styles and its workspace controls lack a single consistent hierarchy. A cohesive visual refresh can make everyday ticket work easier to scan while retaining the existing workflows.

## What Changes

- Establish a restrained, shadcn/ui-inspired visual language with semantic color tokens, consistent typography, spacing, borders, and focus states in light and dark appearances.
- Refresh the workspace shell, inbox filters and results, ticket detail and response editor, knowledge and administration views using coherent control and surface patterns.
- Make loading, empty, error, disabled, selected and destructive states legible and consistent, with responsive and keyboard-accessible interactions.
- Preserve role-based navigation, existing filters, citations, review and approval behavior, and the current API.
- Coordinate with the in-progress `streamline-workspace-navigation` change; build on its resulting navigation rather than introduce a competing information architecture.

## Capabilities

### New Capabilities

- `workspace-visual-system`: Consistent, accessible presentation and interaction states across the workspace.

### Modified Capabilities

None.

## Impact

The vanilla TypeScript SPA markup and CSS are affected across the shell and workspace views. The plan adapts shadcn/ui patterns rather than installing its React components or requiring a UI framework; no backend, API, or new dependency is planned. Existing navigation work must be reconciled before implementation.
