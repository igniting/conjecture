# Conjecture

A short story, published as a single self-contained web page.

**Read it:** https://igniting.github.io/conjecture/

> “Somebody should look at Halvorsen. It is not hard. It is only deep.”

## What's here

| File | |
|---|---|
| `index.html` | The whole site — story, styles, and scripts in one file. No build step, no dependencies, no external requests. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is rather than running them through Jekyll. |

## Design notes

- **Typography first.** A ~34rem measure, an old-style serif stack that resolves to
  Iowan Old Style, Palatino, Charter, or Georgia depending on the reader's machine,
  and drop caps opening each of the ten sections.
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

The page is static, so **Settings → Pages → Deploy from a branch** is all it needs:
pick this branch and the `/ (root)` folder. GitHub serves it within a minute or two.

To read it locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
