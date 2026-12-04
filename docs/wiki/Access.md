# Access

PlatyBrowser is viewed with **MoBIE**, a plugin for [Fiji](https://fiji.sc).
Install the plugin once, then open the published project from its GitHub URL —
or, when editing, point MoBIE at a local clone.

## 1. Install Fiji

Download Fiji for your platform from <https://fiji.sc> and unpack it. Fiji ships
its own Java, so no separate JDK is needed.

## 2. Add the MoBIE update site

1. Open Fiji → `Help › Update…`
2. Click `Manage update sites`
3. Tick **MoBIE**
4. Click `Apply changes` and restart Fiji

`Plugins › MoBIE › Open MoBIE Project` should then appear in the menu.

<!-- TODO(cyril): confirm the exact Fiji menu wording for the current release,
     and whether the update site is still "MoBIE" or "MoBIE-Unstable" for the
     2025 views. Reviewers may be on an older Fiji. -->

## 3. Open the published project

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

## Troubleshooting

<!-- TODO(cyril): the two or three failures you have actually seen — wrong Java,
     update site conflict, plugin not appearing, local XML not falling back to S3
     (what error does the user see?). -->

## Reviewing this resource

<!-- TODO(cyril): the reviewing notes, moved here from the old Reviewing page —
     what is new versus Vergara 2021, how to check a view, known limitations. -->
