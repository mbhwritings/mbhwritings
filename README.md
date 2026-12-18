# MBH Writings — Free GitHub Pages starter

This is a bilingual Urdu/English static website configured for GitHub Pages.

## Publish it free (no domain needed)
1. Sign in or create a free account at https://github.com
2. Create a **public** repository named `mbh-writings`.
3. Upload all files/folders from this ZIP into the repository root. Make sure `.github/workflows/deploy.yml` is included.
4. Open **Settings → Pages**. Under Build and deployment, choose **GitHub Actions** if it is not already selected.
5. Open the **Actions** tab and wait for “Deploy MBH Writings to GitHub Pages” to finish successfully.
6. Your site address will be `https://YOUR-GITHUB-USERNAME.github.io/mbh-writings/`.

## How to add a new novel or daily poetry
Open `index.html` in GitHub, click the pencil (Edit), find `const books=[` and add another object following the examples. Put only a short excerpt that you have the rights to publish in `sampleText`. To update daily poetry, edit the text inside the `id="dailyPoem"` element. Commit the change; GitHub Actions will automatically publish it.

## Important limitations of this free static version
- This is a free sample-preview site. It does not sell books, accept payments, have a secure admin dashboard, or store private uploads.
- Anyone can view source code and public sample text. Do not put full paid manuscripts or private PDF/EPUB files in this public repository.
- Static GitHub Pages cannot enforce DRM, user accounts, private reader access, or prevent screenshots/copying.
- When you are ready to sell full novels, add a backend, private file storage, payment verification and a licensed DRM provider. A custom domain is optional and can be connected later.
- GitHub Pages is intended for static websites and has usage limits; check GitHub's current Pages terms before commercial use.

## Files
- `index.html` — website content and design
- `.github/workflows/deploy.yml` — automatic GitHub Pages deployment
