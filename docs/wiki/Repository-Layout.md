# Repository layout

<!-- TODO(cyril): moved out of the old README. Trim anything that is only of
     historical interest — this page exists so a user can find a file, not to
     preserve the versioning scheme for its own sake. -->

## Directories

The project follows the [MoBIE project specification](https://mobie.github.io/specs/mobie_spec.html).

- `data/project.json` — lists the datasets, names the default one.
- `data/platybrowser_6dpf/` — the active dataset:
  - `dataset.json` — sources and views,
  - `images/local/` — BDV XML metadata for images on EMBL filesystems,
  - `images/bdv-n5-s3/` — BDV XML metadata for the same images in object storage,
  - `tables/` — one directory per segmentation, TSV files of derived attributes,
  - `misc/` — miscellaneous data (bookmarks, extra views).
- `2025_scripts/` — generators for views, tables and probe metadata.
- `2026_views_curated/` — handcrafted cell type views, synced into `dataset.json`.
- `docs/wiki/` — this documentation.

Image data itself is never in git: either N5/HDF5 on EMBL storage, or the public
bucket described in [Access](Access). `images.json` maps image names to viewer
and storage settings.

## Naming

Image names are prefixed `MODALITY-STAGE-ID-REGION`:

| Part | Meaning | Example |
|---|---|---|
| `MODALITY` | imaging modality | `sbem` = serial block-face EM |
| `STAGE` | developmental stage | `6dpf` = six days post fertilisation |
| `ID` | individual animal or acquisition set-up | `1` |
| `REGION` | region covered | `whole`, `parapod` |

So `sbem-6dpf-1-whole-segmented-cells` is the whole-body cell segmentation from
the first SBEM specimen at 6 dpf.

## Tables

Derived attributes live in TSV tables under `tables/<image-name>/`, and every
table directory needs a `default.tsv` with the spatial columns: `label_id`,
`anchor_x/y/z`, `bb_min_x/y/z`, `bb_max_x/y/z`. Additional columns carry gene
expression, morphology clusters, cell type probabilities, and so on.
`label_id` is the segmentation mask identifier and must never change.

When tables do not change between dataset versions, they can be relative
soft-links into the older version instead of copies.

## Legacy scripts (2019–2021)

The 2021 publication's pipeline is kept in the repository for reference and is
no longer maintained:

- `segmentation/` — automated segmentation of cells, nuclei and tissue from EM.
- `registration/` — registration transformations, and
  `registration/apply_registration.py` to apply one to a new input file.
- `analysis/` — gene expression and cell morphology clustering (Snakemake,
  not runnable as-is).
- `mmpb/` — the Python library that bundled the above.

They ran in conda environments that are also kept:

```bash
conda env create -f software/mmpb_environment.yaml    # segmentation + version updates
conda env create -f software/train_environment.yaml   # network training / prediction
```

## Dataset versioning (historical)

Earlier releases were versioned by copying the dataset directory and tagging:
`Z` for updated derived data, `Y` for added derived data, `X` for a new
modality. Since August 2025 the project is not versioned explicitly and relies
on Git instead, with `platybrowser_6dpf` as the single active dataset;
`data/0.0.0` … `data/1.0.1` are frozen snapshots from that scheme.
