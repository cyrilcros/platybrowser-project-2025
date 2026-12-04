# Access

PlatyBrowser is viewed with **MoBIE**, a plugin for [Fiji](https://fiji.sc).
Install the plugin once, then open the published project from its GitHub URL —
or, when editing, point MoBIE at a local clone.

## 1. Install Fiji

Install the **stable** distribution of Fiji:

- [macOS](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-macosx-jdk.zip)
- [Linux](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-linux64-jdk.zip)
- [Windows](https://mirrors.pasteur.fr/fiji/downloads/stable/fiji-stable-win64-jdk.zip)

Fiji ships its own Java, so no separate JDK is needed.

## 2. Add the MoBIE update site

In Fiji: `Help › Update…`, then:

1. Click `Manage Update Sites`
2. Tick **MoBIE**
3. Click `Apply and Close`
4. Restart Fiji

![Help › Update…, Manage Update Sites, tick MoBIE](docs_images/installing_mobie.png)

`Plugins › MoBIE › Open › Open MoBIE Project…` should then appear in the menu.

## 3. Open the project

`Plugins › MoBIE › Open › Open MoBIE Project…` and enter:

| Field | Value |
|---|---|
| Project URI | `https://github.com/cyrilcros/platybrowser-project-2025` |
| Fetch Data Preferentially From | `Remote` |
| S3 Access key | *leave empty* |
| S3 Secret key | *leave empty* |

The default dataset is `platybrowser_6dpf`. MoBIE reads `data/project.json`,
then the dataset's `dataset.json`, and only then the image voxels.

**Note:** the Fiji menu entry *Open Platybrowser* opens the old published
version, without the new data. Use the project URI above.

## Before publication

This project is served from the 2025 repository while the following are still
open:

- move the image data to OME-Zarr v3
- host the data at EBI BioImaging
- serve from the main PlatyBrowser path, so *Open Platybrowser* opens this data

## Where the voxels come from

The `bdv.n5.s3` entries point at EMBL object storage:

| Setting | Value |
|---|---|
| Endpoint | `https://buckets.embl.de` |
| Bucket | `platybrowser-n5-generic` |
| Key prefix | `platybrowser/`, `platybrowser-2025/`, `platybrowser-all-hcrs-temp/` |

The bucket is readable anonymously — no EMBL account or credentials are
required. Expect a slow first load: it is remote over HTTPS, and a whole-body
EM volume is large.

## Open a local copy

Useful when editing views or tables:

```bash
git clone https://github.com/cyrilcros/platybrowser-project-2025.git
```

```
Plugins › MoBIE › Open MoBIE Project…  →  the cloned directory
```

## Troubleshooting

<!-- TODO(cyril): the two or three failures you have actually seen — wrong Java,
     update site conflict, plugin not appearing, local XML not falling back to S3
     (what error does the user see?). -->

## Reviewing this resource

<!-- TODO(cyril): what is new versus Vergara 2021, how to check a view, known
     limitations. -->
