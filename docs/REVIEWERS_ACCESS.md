# Accessing the current PlatyBrowser

For reviewers. Ten minutes, no account needed.

## 1. Install Fiji

Download it from <https://fiji.sc> and unpack. Fiji brings its own Java.

## 2. Add the MoBIE plugin

In Fiji: `Help › Update…` → `Manage Update Sites` → tick **MoBIE** →
`Apply and Close` → restart Fiji.

![Manage Update Sites](docs_images/installing_mobie.png)

## 3. Open the project

`Plugins › MoBIE › Open MoBIE Project…` and enter:

```
https://github.com/mobie/platybrowser-project
```

This is the `main` branch of the project — the version that reflects the
submitted manuscript.

The default dataset is `platybrowser_6dpf`. Image data is streamed from EMBL
object storage (`buckets.embl.de`), so the first view of a source takes a
moment; the bucket is public and needs no credentials.

## If it does not open

Please send us the error message MoBIE shows, and your Fiji version
(`Help › About ImageJ`). Both are enough for us to reproduce it.
