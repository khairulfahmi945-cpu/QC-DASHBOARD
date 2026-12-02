# QC Maintenance Dashboard

Quay crane maintenance plan dashboard: plan status by crane, item and fleet, what is due,
crane arrangement along the Lower and Higher Berth, start of operation and fleet history (2000–2026).

## Files

```
index.html            the whole dashboard in one file (Excel reader and 3D library included)
lib/LICENSE-*.txt     licences of the bundled SheetJS 0.18.5 (Apache-2.0) and three.js r128 (MIT)
data/plan.xlsx        the maintenance plan everyone sees (you add this)
.nojekyll             tells GitHub Pages to serve the files as they are
```

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `qc-dashboard`).
2. Unzip first. Upload everything inside the `qc-dashboard` folder to the repository root, so `index.html` sits at the top of the repo.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the dashboard is at `https://<your-user>.github.io/<repo-name>/`.

Command line instead of the web upload:

```bash
cd qc-dashboard
git init
git add .
git commit -m "QC dashboard"
git branch -M main
git remote add origin https://github.com/<your-user>/<repo-name>.git
git push -u origin main
```

## Update the data (only people who can push to the repo)

1. Rename the latest MASTER FILE QC MAINTENANCE PLAN MONITORING workbook to `plan.xlsx`.
2. In the repo open `data/` → **Add file → Upload files** → drop `plan.xlsx` → **Commit changes**.
   This works from a phone browser too.
3. Everyone who opens or reloads the dashboard sees the new plan. The "File uploaded" date shows
   when the file was last changed.

Without `data/plan.xlsx` the page still works, but an Excel file uploaded in the browser is kept on
that device only.

## Important: who can see it

On a free GitHub account, GitHub Pages needs a **public** repository, so the page **and
`data/plan.xlsx` can be opened by anyone on the internet** who has the link. Only use this for data
your company allows to be public. Private Pages with sign-in needs GitHub Enterprise Cloud.
