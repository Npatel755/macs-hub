# MACS@GT Officer Hub

A one-page website that shows live club metrics from the MACS@GT officer workbook in Google Sheets. Nobody needs Claude, and readers don't need a Google login.

## How it works

The officer workbook has a **Site data** tab that sums up the other tabs: event counts, attendance, outreach, and tasks by officer. You publish **only that tab** to the web as CSV. This page reads that CSV each time someone opens it.

Contact names, emails, task details and notes stay private, because the other tabs are never published.

## Setup (about 10 minutes)

### 1. Publish the Site data tab
1. Open the officer workbook in Google Sheets.
2. **File → Share → Publish to web**.
3. Under "Link", pick the **Site data** tab (not "Entire document"), then choose **Comma-separated values (.csv)**.
4. Click **Publish** and copy the link. It looks like `https://docs.google.com/spreadsheets/d/e/.../pub?gid=...&single=true&output=csv`.

### 2. Connect the page
Open `index.html`, find `CONFIG` near the bottom, and fill in:
- `csvUrl`: the link from step 1.
- `sheetUrl`: the workbook's normal sharing link, which the "Officer tools" buttons open.
- Optional: in `links`, paste a tab's own link (click the tab, copy the address bar; it ends in `#gid=...`) so each button opens that tab directly.

### 3. Put it on GitHub Pages
1. Create a new **public** repo on GitHub, for example `macs-hub`.
2. Upload `index.html` (and this README).
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then click **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/macs-hub/`.

### Preview before connecting
Open the page with `?demo` at the end of the address, for example `.../macs-hub/?demo`, to see it with sample numbers.

## Good to know
- **Refresh delay:** Google updates the published CSV about every 5 minutes, so a change in the sheet can take a few minutes to show up on the site.
- **What's public:** anyone with the site link can see the Site data numbers (counts, event titles, leads and attendance). The repo is public, but it contains no club data, only the page code and the CSV link.
- **Don't rearrange the Site data tab.** The page expects its columns in order: `kind, name, v1, v2, v3, v4, v5`. Adding events, tasks or contacts in the other tabs is fine.
- **To stop publishing:** **File → Share → Publish to web → Stop publishing**. The site will then show "Couldn't load the numbers."
