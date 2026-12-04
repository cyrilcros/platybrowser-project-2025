[![DOI](https://zenodo.org/badge/238514327.svg)](https://zenodo.org/badge/latestdoi/238514327)

# PlatyBrowser

![PlatyBrowser overview](docs/wiki/docs_images/fig1_submission.png)

This repository contains the data, the scripts for data generation and the
viewer configuration for the PlatyBrowser, a resource for exploring a whole-body
electron microscopy volume of a 6-day-old *Platynereis dumerilii* larva
combined with a gene expression atlas and tissue, cellular and ultra-structure
segmentations.
For details, see [Vergara *et al.*, *Cell* (2021)](https://doi.org/10.1016/j.cell.2021.07.017);
the 2025 cell type atlas is
[Oel, Cros *et al.* (bioRxiv 2025)](https://www.biorxiv.org/content/10.1101/2025.10.30.685666v1).
The scripts behind the 2021 data are documented in
[Repository layout](docs/wiki/Repository-Layout.md).

It is accessed with [MoBIE](https://github.com/mobie/mobie), a Fiji plugin
for exploring and sharing multi-modal big image data.

Documentation: [using PlatyBrowser](docs/wiki/Using-PlatyBrowser.md) ·
[data overview](docs/wiki/Data-Overview.md) ·
[repository layout](docs/wiki/Repository-Layout.md)

## Install and open

1. Install the **stable** distribution of Fiji:
   [macOS](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-macosx-jdk.zip) ·
   [Linux](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-linux64-jdk.zip) ·
   [Windows](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-win64-jdk.zip)

2. Add the MoBIE update site
   ([how to install an update site](https://imagej.net/Following_an_update_site#Introduction)):
   `Help › Update…` → `Manage Update Sites` → tick `MoBIE` → `Apply and Close`

3. Restart Fiji.

4. `Plugins › MoBIE › Open › Open MoBIE Project…` and enter:

   | Field | Value |
   |---|---|
   | Project URI | `https://github.com/cyrilcros/platybrowser-project-2025` |
   | Fetch Data Preferentially From | `Remote` |
   | S3 Access key | *leave empty* |
   | S3 Secret key | *leave empty* |

The default dataset is `platybrowser_6dpf`. Nothing needs to be downloaded
first: the image data streams from public EMBL object storage, so no account or
credentials are involved.

**Note:** the Fiji menu entry *Open Platybrowser* opens the old published
version, which does not contain the new data. Use the project URI above.

Details and troubleshooting: [Access](docs/wiki/Access.md).

## Before publication

Still to do, and the reason the URI above is the 2025 repository rather than the
published one:

- move the image data to **OME-Zarr v3**
- host it at **EBI BioImaging**
- switch to the **main PlatyBrowser path**, so that Fiji's *Open Platybrowser*
  entry opens this data instead of the 2021 volume

## Software

The atlas is built from several pieces of code, each in its own repository:

| Tool | Role | Code |
|---|---|---|
| **MoBIE** | the viewer, a Fiji plugin | [mobie/mobie](https://github.com/mobie/mobie) · [Pape *et al.*, *Nature Methods* 20:475–476 (2023)](https://doi.org/10.1038/s41592-023-01776-4) |
| **Matchmaker** | registers HCR volumes to the EM nuclear segmentation, assigning gene expression to individual EM nuclei | [kreshuklab/platy_registration](https://github.com/kreshuklab/platy_registration) |
| **scLocator** | maps snRNA-seq cell types onto EM nuclei, by Bayesian matching over the imaged genes | [kreshuklab/scLocator](https://github.com/kreshuklab/scLocator) |
| snRNA-seq integration | scripts and configuration for the single-nucleus atlas | [Buglakova/platy_scrnaseq_integration](https://github.com/Buglakova/platy_scrnaseq_integration) |

## Citation

If you use this resource, please cite the cell type atlas:

> Oel, Cros *et al.* (2025). A whole-body cell type atlas mapped into an
> electron microscopy volume of an annelid worm.
> [bioRxiv 10.1101/2025.10.30.685666](https://www.biorxiv.org/content/10.1101/2025.10.30.685666v1)

and the original EM atlas:

> Vergara *et al.* (2021). Whole-body integration of gene expression and
> single-cell morphology. *Cell* 184:4819–4837.
> [doi:10.1016/j.cell.2021.07.017](https://doi.org/10.1016/j.cell.2021.07.017)

If you use segmentation or registration functionality, please also include the
appropriate citations, see [segmentation/README.md](segmentation/README.md) and
[registration/README.md](registration/README.md).
For the initial ProSPr gene expression atlas, cite
[Achim *et al.* (2017), *PNAS* 114:5878–5885](https://doi.org/10.1073/pnas.1610602114).

## Contact

| Who | Email | Ask about |
|---|---|---|
| [Detlev Arendt](mailto:arendt@embl.de) | arendt@embl.de | *Platynereis*, the biology, and questions about the atlas |
| [Christian Tischer](mailto:christian.tischer@embl.de) | christian.tischer@embl.de | MoBIE, and software feature requests |
| [Constantin Pape](mailto:constantin.pape@informatik.uni-goettingen.de) | constantin.pape@informatik.uni-goettingen.de | MoBIE, and software feature requests |
| [Anna Kreshuk](mailto:anna.kreshuk@embl.de) | anna.kreshuk@embl.de | the segmentation pipelines |

If you want to contribute data to this resource, please raise an issue in this
repository, write to one of the addresses above, or contact us at
mmplatyb@gmail.com.
