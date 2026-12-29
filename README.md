# @appsfortableau/extension-host

Run Apps for Tableau extensions (SuperTables and more) on any web page, without Tableau. The page
passes its own rows; the extension runs from your Apps for Tableau subscription.

This repository contains compiled builds only.

## Script tag

```html
<div id="table" style="height:520px"></div>
<script src="https://cdn.jsdelivr.net/gh/appsfortableau/aft-extension-host@v0.1.5/dist/extension-host.iife.js"></script>
<script>
  AFTExtensions.mount(document.getElementById('table'), {
    url: 'https://extensions-appsfortableau.infotopics.com/login/<your-token>/', // from the portal
    extension: { id: 'super-tables', encodings: [{ id: 'dimensions', measures: false }, { id: 'measures', measures: true }] },
    data: [{ Region: 'Europe', Sales: 1200 }, { Region: 'Americas', Sales: 950 }],
    storageKey: 'my-dashboard:supertables',
    onSelect: (rows) => console.log('selected', rows),
  });
</script>
```

## ES module

```bash
npm install github:appsfortableau/aft-extension-host#v0.1.5
```

```js
import { mount, getEncodings } from '@appsfortableau/extension-host';
```

- `getEncodings(url)` returns the extension's encodings (which fields it takes).
- `mount(el, options)` returns a viz with `setData`, `setMode`, `configure`, `getSettings`, `rowOf`
  (the row behind a mark number of the extension) and `destroy`. All options are typed in `dist/types/index.d.ts`.
- `formatted: (row, column) => text` gives the text to show for a cell (`$1,235`), and `worksheet` the name the
  extension takes its worksheet to have. `columns` gives Tableau's own name, id and type of a column, and `selected` the rows
  of the selected marks. Inside Tableau its theme, locale and the workbook's fonts are passed on by themselves.
- A cell without a value (`null`) reaches the extension as in Tableau: value `%null%`, text `Null`. Before v0.1.11 it was an
  empty value without a text. In `onFilter` it is the text `null`, as before.

- `frame: 'srcdoc'` is for pages whose Content-Security-Policy has `frame-src 'none'`, such as Tableau
  data apps (Tableau Cloud serves them that way). The host fetches the extension's page and writes it
  into the frame with `srcdoc`, with a `<base href>` to the extension's server and an in-memory
  `localStorage` for sandboxes without `allow-same-origin`. The page's policy must allow the
  extension's origin for scripts, styles and fetch. Configuration dialogs don't open in this mode.

Releases are git tags (`v0.1.5`, …). Always pin a tag in production URLs.

## Licence

Proprietary: see [LICENSE](LICENSE). The library may only be used, unmodified, to run Apps for
Tableau products in your own data apps and web pages. Using it with other extensions, modifying it
or redistributing it for another purpose is not allowed.
