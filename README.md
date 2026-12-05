# Own Words website

Static site. Three pages and one download.

- `index.html`: home page
- `download.html`: install steps
- `privacy.html`: privacy statement
- `downloads/own-words-v3.3.0.zip`: the extension

## Publish on Vercel

1. Create a GitHub repository and push this folder to it.
2. On vercel.com, choose **Add New > Project**, import the repository, and deploy. No build settings are needed; it is a static site.
3. Each push to the main branch updates the live site automatically. Share the `*.vercel.app` address as you work.

## Updating the download

When you release a new version, add the new zip to `downloads/`, then change the file name in `index.html` and `download.html`. Delete the old zip if you do not want it public.
