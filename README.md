# CoreExtractionX website

Static, data-driven CoreX website for CoreExtractionX 2026.1.1. The landing page, routed wiki, offline reference, configuration snapshots and public release view share the current CoreX family theme while keeping CoreExtractionX identity and documentation in product-owned data files.

- Canonical site: <https://wiki-coreextractionx.icewolf23x.dev/>
- Download: <https://modrinth.com/plugin/coreextractionx>
- Issues: <https://github.com/IceWolf23X/CoreExtractionX-issues/issues>

## Local content workflow

From this directory:

```powershell
node tools/sync-plugin-configs.mjs ../plugin .
node tools/build-config-bundle.mjs .
node tools/build-docs-bundle.mjs .
node tools/build-page-meta.mjs .
node tools/build-privacy-page.mjs .
node tools/build-sitemap.mjs .
node tests/validate-theme.mjs
node --test tests/*.test.mjs tests/*.test.cjs
```

The sync command copies only the three allow-listed defaults from `../plugin/src/main/resources/`, normalizes published text to LF, and records source repository/ref/commit provenance. It never reads runtime server data or archives. Article prose lives under `assets/content/docs/`; `docs-content.js` contains only catalog metadata and source paths.

## Editing map

- `assets/js/data/site-config.js`: public identity, links, logo, palette and Modrinth project settings.
- `assets/js/data/landing-content.js`: landing sections and product copy.
- `assets/js/data/docs-content.js`: documentation catalog and navigation hints.
- `assets/content/docs/**/*.html`: independently editable article prose.
- `tools/config-sync-map.mjs`: three-file public default allow-list.
- `assets/js/legacy-routes.js` and legacy root HTML: old URL/bookmark compatibility.
- `SETUP.md`: complete local, sync and validation workflow.

Review the [release notes](https://wiki-coreextractionx.icewolf23x.dev/releases/) for the build that matches your server.

Do not publish or link the private plugin descriptor, server data, credentials or private repository content. Optional private-source automation remains disabled until a repository-scoped read token is configured by the repository owner.

## Public pages and search indexing

The homepage, feature guides, wiki articles, privacy notice and release catalog have individual URLs and initial HTML. The sitemap builder regenerates the directory indexes and lists canonical pages only. Keep the generated HTML alongside the data files for branch-based Pages.

The [release catalog](https://wiki-coreextractionx.icewolf23x.dev/releases/) reads public Modrinth metadata. Each download opens the version on Modrinth. An unavailable or empty response keeps the last valid catalog. See [SETUP.md](SETUP.md) for snapshot refreshes, the privacy notice and verification.
