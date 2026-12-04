# Access

There are two ways in: open the published project from its GitHub URL, or point
MoBIE at a local clone.

## Open the published project

`Plugins › MoBIE › Open MoBIE Project…` and enter the project URL:

```
https://github.com/cyrilcros/platybrowser-project-2025
```

The default dataset is `platybrowser_6dpf`. MoBIE reads `data/project.json`,
then the dataset's `dataset.json`, and only then the image voxels.

<!-- TODO(cyril): once we merge into mobie/platybrowser-project, this URL changes
     to https://github.com/mobie/platybrowser-project and the page must say so —
     keep the swap in one place. -->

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

<!-- TODO(cyril): does local mode fall back to S3 when the `bdv.n5` local XML
     points at paths that only exist on EMBL machines? Say what actually happens,
     including the error a user sees if it does not fall back. -->
