# Tower Hill Educational Institute — live site

This repository holds the **built** website, published with GitHub Pages at
https://akmalnimaladasa.github.io/towerhill-site/

The source code lives in [towerhill-nextjs](https://github.com/AkmalNimaladasa/towerhill-nextjs).
To update the site, change the source, then rebuild with:

```bash
NEXT_PUBLIC_BASE_PATH=/towerhill-site NEXT_PUBLIC_SITE_URL=https://akmalnimaladasa.github.io/towerhill-site npm run build
```

and replace this repository's files with the contents of `out/` (keep `.nojekyll` and this README).
