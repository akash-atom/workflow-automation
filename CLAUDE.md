# CLAUDE.md

## Project overview

Custom JavaScript for a Webflow page, published to npm as `@aw-webflow/workflow-automation` and consumed via the jsDelivr CDN.

## Code conventions

All code in `script.js` must use `var` and ES5 syntax (no `let`/`const`, arrow functions, or template literals) for direct-in-browser compatibility.

## Deployment

1. Push to GitHub
2. Bump the version in `package.json`, then `npm publish --access public`
3. jsDelivr serves it at `https://cdn.jsdelivr.net/npm/@aw-webflow/workflow-automation@<version>/script.min.js`
