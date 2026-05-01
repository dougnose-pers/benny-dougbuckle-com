# benny.dougbuckle.com

Static launch pages, deployed via Cloudflare Pages on every push to `main`.

## Pages

- `/` — landing index, links to current launch pages
- `/the-monitor/` — The Monitor (steel, glass, aluminium — numbered batches of 25)
- `/the-cast/` — The Cast (pigmented Jesmonite terrazzo — poured in batches of 10)

## Stack

Hand-written HTML. No build step. Fonts via Google Fonts CDN. Designed to deploy as flat static files.

## Adding a new launch page

1. Create a new top-level folder, e.g. `the-next-thing/`.
2. Add `index.html` and an `assets/` folder inside it.
3. Add a card to the root `index.html`.
4. Commit and push — Cloudflare Pages rebuilds automatically.

## Local preview

Any static server works:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
