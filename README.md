# p4healthyparksdashboard[README (1).md](https://github.com/user-attachments/files/36684778/README.1.md)
# Precinct 4 Healthy Parks: implementation dashboard (draft)

A single-page, self-contained dashboard. All data and code are inside `index.html`; there is nothing to install or build.

Cost figures are illustrative placeholder allowances, not estimates. Phases are set from HPI rank until Tier 2 and Tier 3 designations are added.

## Publish on GitHub Pages

1. Create a new repository on github.com.
2. Add file > Upload files, and upload `index.html` (and this README).
3. Settings > Pages > Source: Deploy from a branch > Branch: `main`, folder `/ (root)` > Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

On a free GitHub account, Pages sites are public even if you later make the repository private, so check with the client before publishing draft figures.

## Other free hosts

- Netlify Drop (app.netlify.com/drop): drag the folder containing `index.html` onto the page.
- Cloudflare Pages or Vercel: create a project and upload the same folder.

## Updating the data

The data sits in the `DATA` constant near the bottom of `index.html` as JSON: one record per park (name, classification group, HPI rank, lead need, three lens flags) and the cost allowances by classification.
