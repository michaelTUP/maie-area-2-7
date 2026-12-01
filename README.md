# MAIE-AS · Area 2 and Area 7 documents

A simple page for one accreditor. It has no login, large text and big buttons. It lists every file for MAIE-AS Area 2 and Area 7:

- **Self-Survey:** the Self-Survey Report and the supporting evidence.
- **PPP**
- **Compliance Report**

Tapping a file opens the document full screen, with a big **Back** button.

The file list comes from a small, separate Google Apps Script (not the AccrePortal one). New uploads in Drive appear on the page within about 15 minutes.

## Files

- `index.html` is the whole page. The only setting you must fill in is `API_URL` at the top of its script.
- The Apps Script (`Code.gs`) is **not** kept in this public repo because it contains the Drive folder IDs.

## Publish

1. Upload `index.html` to this repo (branch `main`).
2. Go to **Settings → Pages → Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
3. After 1–2 minutes the page is at `https://michaeltup.github.io/maie-area-2-7/`.

## Make a change

- **New Apps Script URL:** edit `API_URL` in `index.html`.
- **Different folders or labels:** edit `AREAS` in `Code.gs` in the Apps Script editor. Then go to **Deploy → Manage deployments → ✏**, choose **New version**, and click **Deploy**.
- **Show new uploads right away:** in the Apps Script editor, run `refresh`.
- **Allow the preview's "open in new window" button:** set `COVER_POPOUT_BUTTON = false` in `index.html`.

## After the visit

1. In Apps Script, run `teardown`. Then go to **Deploy → Manage deployments → Archive**.
2. In this repo, go to **Settings → Pages → Unpublish**, or delete the repository.

The page is hidden from search engines, but anyone with the link can open it and the documents.
