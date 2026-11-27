# SŌMA Home Studio website

Static site for somahomestudio.com.au: one page, no build step.

- `index.html`: the page. Treatments and prices are in the `MENU` list near the bottom.
- `soma-logo.png`, `apple-touch-icon.png`: logo files.
- `CNAME`: the custom domain for GitHub Pages.

## Deploy (GitHub Pages)
Settings → Pages → Source: "Deploy from a branch" → `main` / root.
At the domain registrar, add DNS records:
- A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- CNAME for `www` → `<github-username>.github.io`
Then tick "Enforce HTTPS" once the certificate is issued.
