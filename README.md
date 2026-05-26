# Grand Lake Pine Cottage — Guest Book

Digital guest book for Grand Lake Pine Cottage, New Brunswick.

## Files

| File | Purpose |
|---|---|
| `guestbook.html` | Source file — edit this to update content |
| `guestbook.pdf` | Exported PDF for printing / sharing |
| `render-pdf.mjs` | Script that renders the HTML to PDF |
| `plan.md` | Website build plan |

## Editing content

Open `guestbook.html` in VS Code. Use **Cmd+F** to search for a tag:

| Tag | What it controls |
|---|---|
| `EDIT:wifi` | Network name + password |
| `EDIT:times` | Check-in / check-out times |
| `EDIT:host` | Your phone number |
| `EDIT:safety` | Hospital name + distance |
| `EDIT:restaurants` | Restaurant cards |
| `EDIT:activities` | Things to do + nearby towns |
| `EDIT:goodtoknow` | Trash day, grocery store |
| `EDIT:pets` | Pet policy |
| `EDIT:checkout` | Key return instructions |

Preview live in Chrome by opening `guestbook.html` directly in the browser.

## Export PDF

```bash
npm install   # first time only
npm run build
```
