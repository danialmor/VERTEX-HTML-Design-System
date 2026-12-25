# Device and family architecture

## Fixed device categories

VERTEX Design Studio has exactly two device categories:

1. **Workspace (desktop and tablet):** one shared composition system. Tablet portrait and landscape are layout states within this category, not separate products.
2. **Phone:** an independently authored, mobile-first shell with its own navigation, information hierarchy, touch interactions and motion decisions.

The initial CSS boundary is 768 CSS px. Treat it as a tested default, not a permanent assumption; device category selection must be explicit and must not create additional tablet or foldable categories.

## Independent design families

Each device category owns an open-ended family registry. A family is a complete presentation system, not a color preset: it may define page structure, navigation, component composition, typography, spacing, motion and responsive behavior. Every family has a stable immutable ID, a human-readable unique name, version history and compatibility metadata.

A family can expose multiple theme foundations (at minimum dark and light). Themes alter semantic tokens and surface treatment; they do not erase the family's structural identity. New families and themes are additive. Existing IDs and versions are never silently repurposed.

## Shared contracts

Share domain data, authentication, permissions, routing contracts, accessibility primitives and semantic token interfaces where this does not constrain family-specific presentation. Keep family components namespaced. The workspace and phone shells may consume the same application state while rendering independent layouts.

## Selection, branding and rollback

Persist the owner's selected family independently for each device category and preserve a safe default when a selection is missing or incompatible. Admin-controlled product name, logo and brand tokens are separate from family themes. Preview before selection; record every selection and publish event. Retain prior family versions and provide rollback without deleting newer versions.

## Initial canonical concepts

- UI-001 Nexus — refined dark technological.
- UI-002 Clarity — bright, minimal, user-centric.
- UI-003 Cortex — modular intelligence and automation.
- UI-004 Aurora — immersive spatial translucency.

Reconcile existing Nexus and Aurora records by stable identity before adding aliases; never create duplicate identities. These are parallel directions, not an approved unified visual direction.

## Motion and accessibility

Prefer CSS, SVG and the Web Animations API for routine motion. Keep meaningful static states, honor `prefers-reduced-motion`, provide keyboard and visible-focus behavior, use touch targets appropriate for phones, and avoid continuous high-cost animation when hidden or backgrounded. Do not represent simulated values as live metrics.
