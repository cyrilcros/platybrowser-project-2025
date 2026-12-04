# Data overview

<!-- TODO(cyril): the AGENTS.md in this repo already has most of this, written for
     agents. This page should be the human, reviewer-facing version: same facts,
     no file-layout tables unless they help someone find something. -->

## One dataset

`platybrowser_6dpf` — a whole-body stack of a 6-day-old *Platynereis* larva.
Everything else under `data/` (`0.0.0` … `1.0.1`) is the 2019–2021 publication's
frozen history and is not updated.

## Four kinds of source

| Type | What it is | Examples |
|---|---|---|
| `image` | intensity data | raw EM, ProSPr gene expression, HCR probes |
| `segmentation` | integer-labelled masks + a table | `cells`, `nuclei`, `tissue`, `chromatin` |
| `spots` | point data defined only by a table | gene detections |
| `regions` | annotations that reference a region table | anatomical structures |

## Modalities

- **SBEM** — serial block-face EM, `sbem-6dpf-1-*`.
- **ProSPr** — gene expression mapped onto virtual cells, 200+ genes.
- **HCR-spotiflow** — 2025 additions, many probes, `paper_2025/`.
- **Stainings** — EdU pulse-chase and other labelings.

<!-- TODO(cyril): the ProSPr and SBEM coordinate systems are registered but not
     identical in the lateral plane. Reviewers will notice; one honest line here
     is better than an unexplained shift. -->

## Cell types

Nuclei carry scRNA-seq cluster probabilities (detailed and broad). Those
annotations are propagated to `chromatin`, `cilia` and `traces` through the
`cells_to_nuclei.tsv` chain, so every segmentation can be coloured by cell type
in its default view.

<!-- TODO(cyril): cell count and table count — reviewers ask. The nucleus count
     is ~11,000 (from Fig. 1); confirm the exact number and add it here. -->
