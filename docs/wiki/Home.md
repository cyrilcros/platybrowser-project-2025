# PlatyBrowser

![PlatyBrowser overview](docs_images/fig1_submission.png)

PlatyBrowser is a resource for exploring a whole-body electron microscopy (EM)
volume of a 6-day-old *Platynereis dumerilii* larva, combined with a gene
expression atlas and tissue, cellular and ultra-structure segmentations.

It is a [MoBIE](https://github.com/mobie/mobie) project. MoBIE is a Fiji plugin:
a viewer that combines data — EM raw images, segmentations, registered confocal
images, data tables — into saved views, and lets the user query the data.

The Arendt lab produced a first EM atlas in 2021 (Vergara *et al.*, *Cell*,
[doi:10.1016/j.cell.2021.07.017](https://doi.org/10.1016/j.cell.2021.07.017)).
The viewer originally built for this project was spun off as its own thing in a
*Nature Methods* paper (Pape *et al.*, *Nat Methods* 20:475–476, 2023,
[doi:10.1038/s41592-023-01776-4](https://doi.org/10.1038/s41592-023-01776-4)).

Here we introduce a large update: nuclei have been assigned a cell type identity
by a spatial transcriptomics approach. We combined the EM atlas with a single
nucleus transcriptomics atlas, using cleverly registered HCR as a bridging
modality (Oel, Cros *et al.*, "A whole-body cell type atlas mapped into an
electron microscopy volume of an annelid worm", bioRxiv 2025,
[doi:10.1101/2025.10.30.685666](https://www.biorxiv.org/content/10.1101/2025.10.30.685666v1)).

## Start here

| I want to… | Page |
|---|---|
| Install the viewer and open the project | [Access](Access) |
| Learn the interface and the data | [Using PlatyBrowser](Using-PlatyBrowser) |
| Understand what the data is | [Data overview](Data-Overview) |
| Find a file, or understand the naming | [Repository layout](Repository-Layout) |

## What is in this repository

- `data/platybrowser_6dpf/` — the active MoBIE dataset: sources, views, tables,
  and the BDV XML metadata for every image and segmentation.
- `data/project.json` — the project entry point; it lists the datasets and names
  the default one.
- `2025_scripts/`, `2026_views_curated/` — generators and handcrafted views.

The image voxels themselves are **not** in git. They are read from public object
storage (see [Access](Access)). Please note that as of the end of 2026 we are transitioning the S3 backend (with the goal of hosting at EBI Bioimaging), and converting the images from N5 to OME-ZARR v3. This has taken time because 

`data/0.0.0` … `data/1.0.1` are the 2019–2021 publication's frozen datasets,
kept for reference and no longer updated. `platybrowser_6dpf` supersedes them.
