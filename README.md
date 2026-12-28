# Felix Zhao — Personal Research & Engineering Website V1.0

An English Quarto website designed for GitHub Pages. The source is the set of .qmd documents, the website configuration, and the stylesheet.

## Public identity and privacy

Use **Felix Zhao** as the only public-facing personal name: website titles, author bylines, metadata, profile display names, and new public materials. Do not publish legal-name variants, personal email addresses, or identifying local filesystem paths. The public GitHub account is FelixZhaoTech and the canonical website is https://felixzhaotech.github.io/. Use a privacy-preserving Git commit email. Review prior public commit metadata separately before publishing or migrating.

## Local preview

Install Quarto from https://quarto.org/docs/get-started/ and run from this directory:

```powershell
quarto preview
```

To build the complete static site:

```powershell
quarto render
```

## Deployment: GitHub Pages via GitHub Actions

1. Sign into your own GitHub account. Create a new public repository named exactly `<username>.github.io` for a root-domain personal site, provided that repository does not already exist. If it exists, inspect it first or choose a separate project repository.
2. Publish only reviewed public website source, including .github/workflows/publish.yml and .gitignore. Never upload the private/ directory, credentials, recovery codes, local configuration, or unreviewed files. When uploading through the web interface, do not rely on .gitignore.
3. Under the repository's Settings → Pages → Build and deployment, set Source to GitHub Actions.
4. Open Actions, run "Render and publish Quarto website" manually if it has not yet run; check successful build and deploy.
5. Verify the resulting published URL from Settings → Pages. For a root-domain user site the expected address is https://<username>.github.io/.

No email, profile URL, account username, publications list, downloadable CV or proprietary work has been fabricated. Once the professional links are verified, add them to connect.qmd and optionally the navbar.

Official instructions:
- https://quarto.org/docs/publishing/github-pages.html
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
