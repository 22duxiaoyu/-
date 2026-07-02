# Fidelity Checklist

Use this checklist while inspecting and comparing the reference.

## Structure

- Page width, max-width, columns, section order, and vertical rhythm
- Header, navigation, sidebar, footer, overlays, and sticky/fixed regions
- Breakpoints and reflow behavior at desktop, tablet, and mobile widths
- Empty, loading, error, expanded, selected, and disabled states when visible

## Visual System

- Font family, size, weight, line height, letter spacing, and wrapping
- Backgrounds, text colors, borders, gradients, opacity, and shadows
- Spacing, alignment, corner radii, control sizes, and icon geometry
- Image crop, aspect ratio, focal point, object fit, and lazy-loading behavior

## Interaction

- Hover, active, focus-visible, selected, disabled, and pressed states
- Menus, dialogs, drawers, tabs, accordions, carousels, and tooltips
- Scroll effects, anchors, sticky transitions, animation timing, and easing
- Form validation and feedback without transmitting sensitive information
- Keyboard order, escape-to-close behavior, labels, and accessible names

## Engineering

- No iframe, mirrored remote page, screenshot-as-page, or copied minified bundle
- No secrets, session values, tracking IDs, or protected API calls
- No console errors, missing assets, layout shifts, or horizontal overflow
- Components are maintainable and content substitutions are centralized
- Lint, typecheck, tests, and production build pass when available

## Comparison Order

Fix differences in this order:

1. Missing sections or incorrect state
2. Layout model and responsive behavior
3. Typography and component dimensions
4. Images, icons, colors, borders, and shadows
5. Motion and micro-interactions
