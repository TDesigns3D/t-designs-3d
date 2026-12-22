# Publish T Designs 3D with GitHub Pages

## 1. Extract the ZIP
1. Download `t_designs_3d_github_package.zip`.
2. In Windows File Explorer, right-click it and choose **Extract All…**.
3. Open the extracted folder.
4. Keep `index.html` and the `assets` folder together. The logo is inside `assets`.

## 2. Create a GitHub repository
1. Go to https://github.com and sign in.
2. Click the **+** at the top-right and choose **New repository**.
3. Name it `t-designs-3d`.
4. For the simplest free GitHub Pages setup, choose **Public**.
5. Click **Create repository**.

## 3. Upload the website
1. In the repository, choose **Add file** → **Upload files**.
2. Upload `index.html`, `clicker-designer.html`, `README.md` and `GITHUB-SETUP-GUIDE.md`.
3. Upload the `assets` folder and its logo image. If folder upload is unavailable, create `assets` in GitHub and upload the logo into it.
4. Confirm the structure looks like this (the logo extension must match the file included in your ZIP):

   ```text
   t-designs-3d/
   ├── index.html
   ├── clicker-designer.html
   ├── README.md
   ├── GITHUB-SETUP-GUIDE.md
   └── assets/
       └── t-designs-3d-logo.webp
   ```

5. Scroll to **Commit changes**, enter `Add T Designs 3D website`, then click **Commit changes**.

## 4. Enable GitHub Pages
1. Open the repository's **Settings** tab.
2. Select **Pages** from the left menu.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set branch to `main` and folder to `/(root)`.
5. Click **Save**.
6. Wait a few minutes and refresh the Pages page until GitHub displays the published URL.

Your site address will normally look like:
`https://YOUR-GITHUB-USERNAME.github.io/t-designs-3d/`

Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

## 5. Test your website
1. Open the published URL.
2. Check the logo in the header.
3. Click **Models** and check the catalogue.
4. Click **Custom Clicker** to open its page.
5. Test on desktop and mobile.

## 6. Update the site
1. Open the repository on GitHub.
2. Edit a file using the pencil icon, or choose **Add file** → **Upload files** to upload updated files.
3. Commit the changes.
4. GitHub Pages republishes automatically after the commit.

## 7. Add another model generator
1. Create a new file such as `name-sign-designer.html`.
2. Build the model's customization interface in that file.
3. Edit `index.html` and add a model card linking to `name-sign-designer.html`.
4. Upload both changed files and commit.
5. The new model appears in the Models catalogue.

## Troubleshooting
- **404:** Ensure `index.html` is in the repository root, not inside an extra nested folder.
- **Logo missing:** Check the exact logo filename, extension and `assets/` location. File names are case-sensitive.
- **Old version visible:** Wait a few minutes and refresh with `Ctrl + F5`.
- **Wrong URL:** A project site URL includes the repository name at the end.

## Before taking customer orders
Validate every model's dimensions, tolerances, material, print orientation and exported files on your printer. Do not treat a visual preview as validated production geometry.
