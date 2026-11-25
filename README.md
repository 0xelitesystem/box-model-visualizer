# CSS Box Model Explorer

An interactive CSS box model. Adjust content size, padding, border, and margin per side, toggle box-sizing, and see a live nested diagram with computed total dimensions plus copyable CSS. Everything runs in your browser with no external dependencies and works offline.

**Live demo:** https://0xelitesystem.github.io/css-box-model-explorer/

## Use

1. Set the content width and height.
2. Enter padding, border and margin for each side.
3. Switch box-sizing between content-box and border-box and watch the diagram, totals and explanation update.
4. Click Copy to take the generated CSS.

## Why this exists

With content-box, the width you set is not the width the element takes up, and the difference is easy to get wrong by a few pixels. This tool shows the math live for both box-sizing modes. It is one HTML file with no tracking and no network calls, MIT licensed.

## Features

- Content width and height inputs.
- Per-side padding, border, and margin inputs (top, right, bottom, left).
- box-sizing toggle: content-box (default) versus border-box.
- Live nested diagram with color-coded margin, border, padding, and content layers.
- Computed totals: content box, border box, and margin box dimensions.
- A plain-language explanation of how box-sizing changes the math, updated live.
- Generated CSS with a copy button.
- Dark-mode toggle and keyboard-usable inputs.

## How it works

The tool reads your per-side values and computes the box in the same way a browser does. With content-box, the width and height you set describe only the content, so padding and border are added on top to get the border box. With border-box, the width and height describe the border box, so the content shrinks to fill what is left after padding and border. Margins are always added outside the border box to get the total space the element occupies. The diagram nests real elements so the layers reflect the actual pixel sizes. No network requests are made.

## Privacy

Everything happens locally in your browser. Nothing is uploaded, logged, or sent anywhere. There are no external scripts, fonts, or stylesheets, so the page works offline. You can confirm by opening your browser DevTools and watching the network tab: no requests are made. The only thing the page stores is your light or dark theme choice, in localStorage under the key `theme`.

## Run locally

```
git clone https://github.com/0xelitesystem/css-box-model-explorer
cd css-box-model-explorer
```

Open `index.html` in any modern browser, or serve the folder with `python -m http.server 8000` and visit http://localhost:8000/.

## Build

No build step. The whole tool is one `index.html` file with inline CSS and JavaScript.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
