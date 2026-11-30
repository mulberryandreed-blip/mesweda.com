# Mesweda client portal: Hammer Club

A static site with no build step. Three parts:

| Path | What it is |
|---|---|
| `index.html` | Mesweda client portal. Asks for the six-digit client code, then offers the pitch or the website. |
| `pitch/` | The Hammer Club business development pitch, 13 Arabic slides (`index.html`, then `02.html` to `13.html`). |
| `website/` | The Hammer Club website concept, English with an Arabic switch. |
| `assets/` | Logos and photographs used by all three. |

## Publish on GitHub Pages

1. Create a new repository on GitHub and upload the contents of this folder to it (the files, not the folder itself), keeping `index.html` at the top level.
2. In the repository, open Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

To use your own domain, add it under Settings, Pages, Custom domain.

## Using it

- Client code: `111227`. To change it, edit `var CODE` near the bottom of `index.html`.
- Pitch: use the on-slide Back and Next buttons, or the keyboard. Left arrow, Space or Enter goes forward; Right arrow goes back; Escape returns to the portal. Slides scale to fit the window.
- Website: the language switch is in the header, and in the menu on phones.

## Things to know before sharing

- The code is a presentation gate, not security. It is checked in the browser and is readable in the page source. GitHub Pages sites are public, so anyone with the address of a pitch or website page and a little effort can open it. Do not rely on it to protect confidential material.
- The pitch and website pages send visitors back to the portal if they have not entered the code in that browser tab.
- All pages ask search engines not to index them (`noindex`). Remove that tag from `website/index.html` if the site ever goes live for real.
- The Join form on the website shows a confirmation but does not send anything anywhere, and the WhatsApp button has no number yet.
- Opening hours, membership options, coach details and the equipment list are placeholders awaiting confirmed information from Hammer.
- Fonts load from Google Fonts, so pages need an internet connection to look right.
- Scroll-linked effects on the website need a current version of Chrome, Edge or Safari; other browsers show the page without them.
