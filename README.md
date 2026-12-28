# Ria – portfolio website

Static site: no build step. Files: `index.html` and the `images/` folder.

## Put it live with GitHub Pages
1. Sign in to github.com and click **New repository**. Name it (for example `portfolio`), keep it **Public**, click **Create repository**.
2. On the new repo page click **uploading an existing file**. Drag in **everything inside this folder** (`index.html`, `.nojekyll`, and the whole `images` folder), then click **Commit changes**.
   Tip: if the `images` folder won't drag in, unzip first and drag the folder itself, not the zip.
3. Go to **Settings, then Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes. Your site appears at `https://YOUR-USERNAME.github.io/portfolio/`.

## Replace a picture
Put the new image in `images/` with the same file name, or use a new name and update the matching `<img id="a-...">` line near the bottom of `index.html`.

## Placeholders to replace
GeekLearn and Prolead currently show simple wireframe stand-ins. In `index.html`, find the `PLACEHOLDERS` comment inside the `var P=[` list, swap `w:[...]` for `s:[['image-id','Label'],...]`, and add each image to the hidden `assets` block.

## Before you share the link
The water purifier project shows research and sketches only. Make sure that is cleared with the client. The lounge chair is labelled "KeyShot + AI scenes", so keep that label accurate.
