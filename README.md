# Nexora POS & Inventory — Pharmacy & Clinic Edition

Standalone deployment package for the Nexora Pharmacy & Clinic Edition.

## Cloudflare Pages settings

- Connect this repository to Cloudflare Pages.
- Framework preset: None
- Build command: leave blank
- Build output directory: `/` (repository root; if the dashboard rejects `/`, use `.`)
- Root directory: `/` (repository root)
- No environment variables are required for the static app shell.

The application entry point is `index.html`. Keep `manifest.webmanifest`, `sw.js`, `_headers`, and the `icons/` directory at the repository root.

## Offline behaviour

The app shell is cached by `sw.js` after the first successful online visit. Open the deployed URL once while online and wait for the service worker to activate before testing offline. Browser storage is local to each device/browser profile.

The Pharmacy Edition service worker uses a Pharmacy-specific cache namespace and only deletes older Pharmacy caches. It does not delete caches belonging to other Nexora apps sharing the same origin.

## Important data note

The interface stores records in browser localStorage. Offline availability does not automatically replicate data between devices. If backend synchronisation is configured, it can only run when connectivity is available. Verify the configured backend endpoint and test sync before using this in live pharmacy operations.

## Deployment update note

When changing the app shell, increment `VERSION` in `sw.js` so installed clients download the new cached version.
