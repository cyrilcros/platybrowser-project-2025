# For reviewers

<!-- TODO(cyril): the one page only this branch needs. What should a reviewer be
     able to check here, and what is out of scope for them? -->

## What is new compared with Vergara et al. 2021

<!-- TODO(cyril): bullet list. Handcrafted views, cell-type predictions,
     HCR-spotiflow data, curated cell types, shell halves, neuron traces, the
     S3 re-point. Say which figure or section each one serves. -->

## Checking a claim

Every view in this project is a JSON object in `data/platybrowser_6dpf/dataset.json`
(or a file under `2026_views_curated/`). To check one:

1. Open it from its dropdown in MoBIE.
2. Read the view's `sourceDisplays` to see which sources and table columns it uses.
3. Find the table under `data/platybrowser_6dpf/tables/` and inspect the column.

Nothing is hidden in a binary blob: the segmentation masks are the only opaque
part, and their metadata is in the tables.

## Known limitations

<!-- TODO(cyril): be explicit. Registration mismatch in X/Y, single timepoint,
     traces from two people with independent numbering, cell-type models trained
     on this animal so not validated across animals. Reviewers respect a stated
     limitation far more than a discovered one. -->

## How to report something

<!-- TODO(cyril): issue tracker on the fork, or email? One line. -->
