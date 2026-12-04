# PlatyBrowser

PlatyBrowser is a resource for exploring a whole-body electron microscopy (EM)
volume of a 6-day-old *Platynereis dumerilii* larva, combined with a gene
expression atlas and tissue, cellular and ultra-structure segmentations.

It is a [MoBIE](https://github.com/mobie/mobie) project: the images, segmentations
and tables live in this repository, and the MoBIE Fiji plugin is the viewer.

<!-- TODO(cyril): one or two sentences on what a reader should do first.
     Keep this page short — it is the landing page, not the manual. -->

## Start here

| I want to… | Page |
|---|---|
| Install the viewer | [Install](Install) |
| Open the project | [Access](Access) |
| Learn the interface and the data | [Using PlatyBrowser](Using-PlatyBrowser) |
| Understand what the data is | [Data overview](Data-Overview) |
| Check what is new versus Vergara et al. 2021 | [For reviewers](Reviewing) |

## What is in this repository

- `data/platybrowser_6dpf/` — the active MoBIE dataset: sources, views, tables,
  and the BDV XML metadata for every image and segmentation.
- `data/project.json` — the project entry point; it lists the datasets and names
  the default one.
- `2025_scripts/`, `2026_views_curated/` — generators and handcrafted views.

The image voxels themselves are **not** in git. They are read from public object
storage (see [Access](Access)).

<!-- TODO(cyril): decide whether legacy dataset directories (data/0.0.0 … 1.0.1)
     get a mention here, a footnote, or nothing at all. -->
