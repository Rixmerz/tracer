---
name: design-system
description: Choose the documented design system a TRACER product is built on, the style it wears and the brand overlay that adapts it, from the design catalog (part of phase 1, identity)
argument-hint: "[what the product is and who uses it]"
disable-model-invocation: true
---

Choose the design system for "$ARGUMENTS". Follow the `tracer` skill's rules.
No production code is written in this command.

The product is built on a design system that already exists, is documented
by its owner and is known to work: its rules, tokens, components and
accessibility come from its documentation. Never invent a design system for
the project, and never write one from memory. A company's identity is a
brand overlay on that base, and a visual style is applied the same way.

Use the `tracer-design-catalog` tools. If they are not available, read
`${CLAUDE_PLUGIN_ROOT}/catalog/systems.json` and `styles.json` directly.

## 1. Read the context

Read `docs/tracer/contract.md` and `docs/tracer/audiences.md`: the audience,
their devices, their language (Japanese text needs a system built for it),
the density of the work (dense data or reading), the platform and the stack.
If the company already has a design system of its own, documented and in
use, that is the base: skip to step 4.

## 2. Propose base systems

Call `search_design_systems` with that context (and `platform`, `japanese`
when they apply). Present two or three with their reasons, packages and
licenses (`get_design_system`). Say any license limit plainly (some are tied
to their owner's platform). The outcome owner chooses; record why.

## 3. Propose a style, if the identity needs one

When the contract or the owner asks for a look beyond the base (calm craft,
editorial, technical dark…), or the client's trade has one of its own (a
law firm, a hotel, a studio), call `search_styles` with that trade. Never
answer a brand request with an aesthetic you invent. A style brings traits and
risks, never components or tested values. Prefer a style whose `carriers`
include the chosen base; if not, say why the base still fits. Then produce
the two or three identity variants of phase 1 as overlays of this one base.
Each variant names where its palette, type and motion come from in the
client's world (their documents, materials, trade), and passes
`check_genericity`: a template palette or a page of entrance effects is not
an identity.

## 4. Write the design system file

Call `design_system_brief` with the base (and the style) and write the
result to `docs/tracer/design-system.md`, or start from
`${CLAUDE_PLUGIN_ROOT}/templates/design-system.md`. Fill the overlay table
with the chosen variant: one row per base token or rule changed, its base
value from the system's documentation, the new value and the reason. Write
every color pair the overlay sets as `#fg on #bg`.

## 5. Check the overlay

Call `check_overlay` with the base id and the table: besides the generic
rules, it refuses a row that changes what the base keeps fixed (its
`limits`), and some systems are used as published, with no overlay at all.
Then call `check_contrast` for any pair it cannot read. Fix every problem before it is approved: a row
without a base rule is an invented rule, a row that weakens focus, contrast,
target size, labels, motion or errors is refused, and a pair under AA is
changed. Record the choice in `identity.md` with a link to
`design-system.md`. `identity.md` also states the theme (light, dark or both,
and why, from the client's world); a page never inherits the viewer's theme
unless that line says so. Record every theme the product offers in the
`Themes` table of `design-system.md`, each against the audiences' `Expected
themes` lines. A single theme needs the reason written there, signed by the
outcome owner (name and date); without it the panel raises a finding.

## 6. Hand over

Every slice reads `design-system.md` before any interface code, installs the
packages it lists, and uses the base's components and tokens; a component
the base lacks is built from its tokens and documented there as an addition.
The verifier checks each screen against the base's documentation and the
overlay, and measures the render with layout-inspector's
`check_design_system` (the token prefixes and the overlay values are in
`design-system.md`).
