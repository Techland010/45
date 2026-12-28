# Tech Land PS4 Offline Host

Two supplied host packages are kept in separate directories, with a common selector at the repository root.

## GitHub Pages
Extract the ZIP and upload the contents (including .nojekyll) to the root of your repository, not into an additional wrapper directory. Enable GitHub Pages from the main branch and /(root).

- Selector: `index.html`
- 14.04: `1404/cache.html` (direct host: `1404/index.html`)
- 14.05: `1405/cache.html` (direct host: `1405/index.html`)

Use the exact matching firmware. Bookmark the version's direct host address for offline access; the separate home cache is intended for the selector. Browser AppCache behavior and actual console execution require testing on the target PS4. Do not infer a successful jailbreak from the selector or static checks.

## Credits
Original host: KAR0218. 14.04: Afterglow-AfUnix / GoldHEN. 14.05: Exlpo / GoldHEN. The supplied host packages' scripts and binary assets are preserved. Tech Land customizes the presentation, selector and cache declarations.

## Static hosting notes
The supplied code contains optional telemetry/logging URLs and a hidden results.log link. GitHub Pages is static and does not provide these server endpoints. They remain untouched; their runtime behavior on target hardware has not been tested.
