# Connells Group – Case Event UI (GitHub Pages)

This repo is ready for **GitHub Pages** and **website-only upload**. A GitHub Action in `.github/workflows/pages.yml` will build and publish the site automatically.

## 1) Create the repository
- On GitHub, click **New** → name it **connells-case-ui** (or your preferred name) → **Create repository**.

## 2) Upload via the website
- On the empty repo page, click **“uploading an existing file”** (or **Add file → Upload files**).
- Drag & drop **all files and folders** from this ZIP (including the hidden `.github/` folder).
- Click **Commit changes** to the `main` branch.

> If your repo name is not `connells-case-ui`, edit `vite.config.ts` online to set:
> ```ts
> export default defineConfig({ base: "/<YOUR-REPO-NAME>/" })
> ```

## 3) Enable GitHub Pages
- Go to **Settings → Pages**.
- Set **Source** to **GitHub Actions**.
- Open the **Actions** tab to watch the build. When done, your site will be live at:
  `https://<YOUR-USER>.github.io/<YOUR-REPO-NAME>/`

### Extras
- `404.html` included to route SPA refreshes back to `index.html`.
- Local preview (optional): `npm install && npm run dev`.
