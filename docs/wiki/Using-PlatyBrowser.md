# Using PlatyBrowser

<!-- TODO(cyril): this is the page that matters most for a new user and the one I
     know least about. Suggested shape below — cut freely. -->

## The interface, in one picture

MoBIE gives you three things: a 3D/2D viewer, a list of **sources** (images,
segmentations, spots) with a display panel each, and a menu of **views** that
set those displays up for you.

## Views

Views are saved viewer states, grouped into dropdowns by *UI selection group*:
`prospr`, `sbem`, `sbem-segmentation`, `Figures Vergara2021`,
`2025-paper-cell-type-predictions`, `curated_views`, `anatomical-views`, …

A view either **replaces** the current state (exclusive: figure panels,
curated cell types) or **layers on top** of it (additive: single genes,
segmentation overlays). Toggling an additive view is the fast way to explore.

## Colouring segmentations

Segmentation displays colour by a table column. Two common cases:

- `lut: glasbey` with no column — one arbitrary colour per object.
- `colorByColumn: <column>` — colour by that column's value, either
  categorically (`glasbey`) or numerically (`viridis`, `blueWhiteRed`) with
  `valueLimits` scaling the ramp.

## Tables

`showTable: true` opens the table for a segmentation. Columns include the
mandatory `label_id`, `anchor_*`, `bb_min_*`, `bb_max_*` plus whatever else was
derived — gene expression, morphology clusters, cell-type probabilities.

<!-- TODO(cyril): add screenshots. One annotated screenshot per section beats
     another paragraph. Store them in docs/wiki/images/ -->
