# CoreExtractionX website setup

## Requirements

- An existing Node.js runtime supported by the repository tools.
- The local `../plugin` checkout only when refreshing public defaults.
- No npm install is required for the repository's Node validation tools.

## Edit product content

Identity, URLs, release source, logo and colors live in `assets/js/data/site-config.js`. Landing prose lives in `landing-content.js`. The wiki catalog lives in `docs-content.js`; article bodies live under `assets/content/docs/`.

Keep article IDs lowercase and limited to letters, digits, hyphens and one group slash. Add stable heading IDs when a section may be linked. Keep the four groups `overview`, `getting-started`, `paper` and `reference` unless the shared engine is deliberately changed.

## Hero preview

`assets/js/data/site-config.js -> assets.heroPreview.images` currently contains one supplied CoreExtractionX logo, so the preview rendered by `index.html` is a static image without rotation controls. `objectFit: 'contain'` keeps the complete logo visible. Replace or extend that public array when real product captures are available; two or more valid images activate the shared gallery behavior.

## Refresh public plugin defaults

The manifest allow-lists only `config.yml`, `ores.yml` and `messages.yml` from `src/main/resources/` in source repository `IceWolf23X/CoreExtractionX-plugin` at ref `main`.

```powershell
node tools/sync-plugin-configs.mjs ../plugin .
node tools/build-config-bundle.mjs .
```

The sync writes LF-normalized public snapshots under `synced-configs/paper/` and provenance in `synced-configs/.sync-state.json`. It intentionally excludes the descriptor, runtime data, logs, archives and build output.

## Rebuild article bodies

```powershell
node tools/build-docs-bundle.mjs .
node tools/build-page-meta.mjs .
node tools/build-privacy-page.mjs .
node tools/build-sitemap.mjs .
node tools/build-docs-bundle.mjs . --check
```

The first command writes the offline bundle used by `file://` and hosted routes. The remaining commands refresh the page metadata, notice and directory indexes, then check the article bundle.

## Validate locally

```powershell
node tests/validate-theme.mjs
node --test tests/*.test.mjs tests/*.test.cjs
```

Use the browser acceptance command documented by the shared test harness when its Playwright runtime is available. Validate landing, wiki routes, configuration mounts, search, release cache fallback, responsive navigation, dark mode and every legacy page/anchor.

## Optional private-source automation

The synchronization workflow reads `tools/config-sync-map.mjs`. Manual and dispatch runs must skip with a clear notice when `COREX_PLUGIN_READ_TOKEN` is absent. Configure only a repository-scoped read token for the private plugin repository. Never place the token in JavaScript, docs, snapshots, logs or commits.

## Downloads and releases

The [release catalog](https://wiki-coreextractionx.icewolf23x.dev/releases/) groups public CoreExtractionX versions and changelogs from Modrinth. Select a build to open its exact Modrinth version page.

The public Modrinth API requires no key. The browser reuses a valid catalog for 15 minutes. A failed or empty refresh keeps the last valid data. Without a local cache the page starts from the bundled snapshot.

The daily release workflow updates the snapshot and static release page together. To refresh them manually, run both commands from the website root.

```powershell
node tools/build-releases.mjs .
node tools/build-sitemap.mjs .
```

## Privacy and search indexing

Edit `assets/content/privacy.json` for the controller, providers and storage notice. Update `assets/content/seo.json` for the homepage and reference metadata. The catalog in `assets/js/data/docs-content.js` supplies article names, summaries and stable routes. Use `assets/js/data/landing-content.js` for feature pages.

Run the build commands above after edits. Include regenerated HTML under `docs/`, `features/`, `releases/` and the repository root in a branch-based deployment. Keep the product domain in `CNAME` aligned with `links.official`. Check canonical URLs, the sitemap directive in `robots.txt` and a nested article URL served over HTTP. The standalone `reference.html` entry remains available with `noindex,follow`.

```powershell
node tests/validate-theme.mjs
node --test
node tools/prepare-pages.mjs .
```

The public artifact goes to `_site/`. Review it before publishing.
