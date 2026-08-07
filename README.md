# Conjecture

A short story, published as a single self-contained web page.

**Read it:** https://igniting.github.io/conjecture/

> “Somebody should look at Halvorsen. It is not hard. It is only deep.”

## What's here

| File | |
|---|---|
| `index.html` | The whole site — story, styles, and scripts in one file. No build step, no dependencies, no third-party requests. |
| `fonts/` | Literata, latin subset, roman and italic. Self-hosted, so the page still calls out to nobody. `OFL.txt` is the licence. |
| `.github/workflows/deploy.yml` | Publishes the site to GitHub Pages on every push to `main`. |
| `.nojekyll` | Belt and braces. The Actions deploy never runs Jekyll, but this keeps the files serving as-is if the site is ever published straight from a branch instead. |

## Design notes

- **Typography first.** Literata — a variable serif drawn for long-form reading on
  screen — at a 40rem measure, which puts lines at ~59 characters on average and 70
  at the widest. Drop caps open each of the ten sections. The font is self-hosted
  and preloaded; if it fails, the page falls back to Iowan Old Style, Palatino,
  Charter, or Georgia depending on the reader's machine.
- **Two rooms.** Light mode is warm paper. Dark mode is a blackboard — chalk-green
  accents on slate. The page follows the system setting and remembers a manual
  override in `localStorage`; the theme is applied before first paint, so there is
  no flash.
- **Quiet chrome.** A hairline reading-progress bar and a single toggle. Nothing else
  moves.
- **Prints properly.** Black on white, no interface furniture, no orphaned headings.
- **Respects `prefers-reduced-motion`**, works without JavaScript (you lose the
  progress bar and the toggle, not the story), and reflows to phone width.

## Publishing

Every push to `main` triggers `.github/workflows/deploy.yml`, which uploads the
repository as a Pages artifact and deploys it. There is no build step to wait on;
a deploy takes well under a minute.

The workflow passes `enablement: true` to `actions/configure-pages`, so it turns
Pages on by itself the first time it runs. The only setting it cannot change for
you is the source: **Settings → Pages → Build and deployment → Source** must read
**GitHub Actions** rather than *Deploy from a branch*.

To read it locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
