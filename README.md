# OneFlow 2027–31 · Snowtex & SaRa

A static dashboard (no build step). It has a **view panel** for everyone and an **edit panel** at `/#admin` (or `/admin/`).

## Files
- `index.html`: the whole app
- `data.json`: the published projects and site defaults (the view panel loads this)
- `admin/index.html`: shortcut that opens the edit panel
- `.nojekyll`: keeps GitHub Pages from processing the files

## Publish on GitHub Pages
1. Create a new GitHub repo and upload all of these files to the `main` branch.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. After about a minute it is live at `https://<your-user>.github.io/<repo>/`.

Cloudflare Pages works too: connect the repo, leave the build command empty and set the output directory to `/`.

## Live updates (edit panel → view panel)
1. In the edit panel click **Live publishing setup** and enter your repo (`owner/repo`), branch and a fine-grained GitHub token limited to that repo with *Contents: Read and write*. The token stays in your browser only.
2. Click **Save & publish** (or press Ctrl+S). It commits `data.json` to GitHub.
3. Every open view panel checks for new data about every 45 seconds and refreshes itself. No reload needed.

On GitHub Pages the repo is detected automatically. On Cloudflare Pages or a custom domain, set it once in `index.html`: `window.OF_CONFIG={adminHash:"",repo:"owner/repo",branch:"main"}`.

## Edit the dashboard (manual way)
1. Open `/#admin`. The first time, create a password (6+ characters).
2. Edit projects in the table, change the banner message, and optionally click **Save current look as site default**.
3. Click **Download data.json** (or **Copy JSON**), then replace `data.json` in the repo and commit.
4. Refresh the site after a minute. Everyone now sees the changes.

Edits you make in the panel are a draft that lives only in your browser until you commit `data.json`.

## Set a permanent password for the live site
1. In the edit panel open **Password tool**, type the password and copy the hash.
2. In `index.html` find `window.OF_CONFIG={adminHash:""}` and paste the hash between the quotes. Commit.

## Security note
This is a static site, so the password is a browser-side gate. It keeps casual visitors out of the editor, but it is not real protection for the data. What actually controls the live data is who can commit to your repo, so keep write access limited. For a true login, put the site behind Cloudflare Access or a similar service.
