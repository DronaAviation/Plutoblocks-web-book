# Pluto Blocks Web Book

The learning site for **PlutoBlocks V4**: the project book and the guide book in one place. The PlutoBlocks app opens it.

Live site: https://dronaaviation.github.io/Plutoblocks-web-book/

| Part | Address | What it has |
| --- | --- | --- |
| Start page | `/` | Every project, and a link to the guide book |
| Project book | `/#intro`, `/#p0`, `/#p9` … | Step-by-step projects with C++ blocks |
| Guide book, C++ | `/block-guide/` | What every C++ block does |
| Guide book, Python | `/block-guide/python.html` | What every Python block does |

It is a static site made of HTML, CSS and JavaScript. There is nothing to install or build.

## Flight controllers

The project book has two versions. Readers pick theirs under **Flight controller**.

| File | Flight controllers | Drones |
| --- | --- | --- |
| `assets/primus-x2.json` | Primus X2, Primus V5 | Pluto X, Pluto 1.2 |
| `assets/primus-v4.json` | Primus X, Primus V4 (older) | Pluto X, Pluto 1.2 |

Most projects are the same in both files. When you change one, check the other.

## Run it on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` by double-clicking does not work, because browsers block it from loading the JSON files.

## Files

```
index.html                Start page and project book
assets/
  primus-x2.json          Project pages for Primus X2 / V5
  primus-v4.json          Project pages for Primus X / V4
  projects.css            Styles for the project book only
  img/                    Project pictures
block-guide/
  index.html              C++ block guide
  python.html             Python block guide
  style.css               Colours, type and navigation, shared by every page
  gbassets/               Logo and C++ block pictures
  pyassets/               Python block pictures, named after the block type
  fonts/
*.pdf                     Project book as PDF, for Primus X2 / V5
```

## Change a project

Each page is one entry in the JSON file:

```json
"p9": {
  "title": "Project 1: Color Wheel",
  "html": "<div class=\"card\"><h2>Challenge</h2><p>…</p></div>"
}
```

- The title must look like `Project <number>: <name>`. The number goes in the coloured square and the name goes in the menu.
- Put the whole page inside one `<div class="card">`.
- Do not use inline styles. Use these instead:

| For | Write |
| --- | --- |
| A heading | `<h2>…</h2>` |
| A picture | `<figure class="shot"><img src="assets/img/43.png" alt="…" width="1389" height="1871"></figure>` |
| Pictures side by side | `<div class="figures"><figure>…</figure><figure>…</figure></div>` |
| A tip or note | `<div class="note"><ul><li>…</li></ul></div>` |
| A reminder | `<div class="note remember">…</div>` |
| A table | `<div class="table"><table>…</table></div>` |

Set `width` and `height` to the size on screen. For a screenshot from a Retina display, that is half its pixel size.

## Add a project

1. Add the page with a new ID, such as `p19`.
2. Add the ID to `_meta.order`. This sets the order of Back and Next.
3. Add the ID to a group in `_meta.groups`. This sets its place in the menu.
4. Check that the JSON is valid, then open the page on both flight controllers.

Keep the ID of a page once it is published, so that old links still work.

## Add a block to a guide

Copy a card in the right section and change the picture, the description and the tip. Add `wide` to the card for a picture wider than 306 px, or `full` for one wider than 676 px.

```html
<article class="card wide">
    <img src="pyassets/pluto_connect.png" alt="Connect to Pluto at 192.168.1.100 block" style="width: 375px;">
    <p>Connects to Pluto at the address you type, then waits 1 second.</p>
    <p class="tip"><span>Tip:</span> Use it to fly a second drone.</p>
</article>
```

**Save as PDF** in each guide uses the browser's print window, so there is no separate PDF to update.

## Publish

GitHub Pages publishes the `main` branch. A change is live a minute or two after it is merged.
