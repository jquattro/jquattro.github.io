# johnquattrochi.com — Quarto source

Personal academic website built with [Quarto](https://quarto.org) and hosted free on GitHub Pages.

## Files

| File | Page |
|---|---|
| `index.qmd` | Home |
| `research.qmd` | Publications (copy a `::: {.pub}` block to add a paper) |
| `teaching.qmd` | Courses |
| `cv.qmd` | Bio and CV highlights |
| `u5mr-bias.qmd` | Under-5 mortality bias app |
| `files/` | PDFs (CV, papers) and the favicon |
| `styles/site.scss` | The whole design: fonts (Archivo, IBM Plex Mono), black/white/orange colors, grid layout |

Old WordPress addresses (`/research/`, `/bio-cv/`, `/bias/`) redirect to the new pages.

## Edit and preview

```
quarto preview
```

This opens the site in your browser and refreshes as you save.

## Publish

Pushing to the `main` branch on GitHub triggers `.github/workflows/publish.yml`, which builds the site and publishes it to the `gh-pages` branch. In the repository's **Settings → Pages**, set the source to the `gh-pages` branch.

## Custom domain (optional)

To keep `johnquattrochi.com`:

1. Transfer the domain from WordPress.com to a registrar (Cloudflare, Porkbun, Namecheap: about $10–20/year), or keep it at WordPress.com on a domain-only plan.
2. Add a file named `CNAME` to this folder containing `johnquattrochi.com`, and change `site-url` in `_quarto.yml`.
3. At the registrar, point DNS to GitHub Pages: four `A` records for `@` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a `CNAME` record for `www` → `<username>.github.io`.
4. In **Settings → Pages**, enter the custom domain and tick **Enforce HTTPS**.
