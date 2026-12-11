Run from the root of this standalone repository with Node.js 22 or newer and npm.

```sh
npm ci
npx playwright-core install chromium
npm test
```

Set `CHROME_BIN` to an existing Chromium executable to use that browser. The tests open the built plugin and simulate the storage, secretary chat and preview services in a separate browser context for each scenario.

The report tests verify full-page preview bounds and archive navigation, draft preview and cancellation, saving to the same report while keeping its Home assignment, and storage conflict recovery. A test iframe checks the rendered visibility and palette of the HTML sent to `reportPreview`. Use Atelier Desktop to verify the host's native report view.

After changing the plugin source, run `npm run build` and commit the regenerated `dist/ui.js` and `hoh-package.json`. `npm test` checks the TypeScript source and verifies the bundle and its SHA-256 digest before opening the plugin in Chromium.

For a Marketplace update, prepare this repository's own [marketplace.json](../marketplace.json)
with scripts/publish-plugin.py from an Atelier checkout after committing the checked
runtime files. Push the publication and keep the atelier-plugin topic enabled.
The publication retains previousDigests so existing installations can update.
No central catalog edit or Atelier rebuild is needed.
