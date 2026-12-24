# CoreExtractionX website architecture

`index.html` and `reference.html` are shared shells. Product identity and public links come from `assets/js/data/site-config.js`; landing sections come from `landing-content.js`; the wiki catalog comes from `docs-content.js`; prose comes from `assets/content/docs/**/*.html`.

The documentation builder assembles article bodies into `assets/js/generated/docs-bodies.js` for offline `file://` use. Three configuration articles declare `configFile` IDs and mount LF-normalized snapshots from `assets/js/generated/config-files.js`.

```text
CoreExtractionX-plugin/src/main/resources (three allow-listed YAML files)
  -> tools/config-sync-map.mjs
  -> synced-configs/paper/ + provenance
  -> tools/build-config-bundle.mjs
  -> assets/js/generated/config-files.js
```

The browser never receives a private token. The public catalog and download destinations come from Modrinth. Legacy root pages run `assets/js/legacy-routes.js` to preserve old page and section bookmarks.

Runtime data, the plugin descriptor, logs, JARs, archives and credentials are outside the public-data pipeline.

## Public routes and offline use

Run `node tools/build-sitemap.mjs .` after rebuilding bundles. The public page generator writes static HTML under `docs/`, `features/` and `releases/` and refreshes the landing and reference markup. Commit these outputs for root-based GitHub Pages. The deployment artifact includes only generated directory indexes, never internal Markdown.

The browser maps known wiki hashes to the corresponding directory and heading on HTTP. Local file previews retain hash routing from `index.html`. The reference combines all articles offline. The interactive Releases page reads public Modrinth versions and uses the latest valid cached or bundled catalog on failure.
