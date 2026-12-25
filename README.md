# Little Garden

A lightweight, self-contained low-poly garden journey created with HTML, CSS, vanilla JavaScript, WebGL and Web Audio. No installation, framework, CDN or external art assets required.

## Play

- Open index.html in a modern browser, or open the published GitHub Pages link.
- Choose a cat name and color; follow the winding garden path. Keyboard: W/A/S/D or arrow keys. On touch devices, use the arrow buttons or tap "Ikuti jalan" to walk automatically (tap again to stop).
- Progress is stored in localStorage in the same browser. The restart button clears it. Audio is optional and starts only when enabled.
- On WebGL-incompatible browsers, the game uses a lightweight illustrated 2D fallback; the interaction and text remain available.

## Edit the content

1. Open config.js.
2. Change the text inside the quotation marks. Keep the quotation marks, commas and brackets intact.
3. Change the WhatsApp number in the whatsapp section using the country code without +, spaces or hyphens.
4. Commit the edited file to main. GitHub Pages will redeploy it automatically.
5. Preview and verify both response links; they open WhatsApp drafts, never send messages automatically.

The name, greeting, three message cards, invitation, signature, scratch feedback and both responses are configured in config.js. Text surrounded by ** is shown in bold in message cards.

## Develop locally

Open index.html directly or run a local static server from this directory:

    python -m http.server 8000

Then visit http://localhost:8000 in your browser.

## Deployment

In GitHub: Settings > Pages > Deploy from a branch > main > / (root) > Save.

All site files and the configuration are public when deployed in a public repository. The robots directives request search engines not to index it, but are not access control.

