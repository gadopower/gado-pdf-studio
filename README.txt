Gado PDF Studio — PWA package

Contents:
- index.html: original application, preserved with PWA metadata and service-worker registration
- manifest.json: installable app metadata
- sw.js: app-shell caching for offline launch after first successful load
- icon.svg: app icon

Deployment:
Upload all four files to the same directory on an HTTPS-enabled static host. Open the directory URL in Chrome/Edge, allow the first load to finish, then use Install app / Add to Home Screen.

Notes:
- Service workers require HTTPS (localhost is allowed for testing).
- This package caches the app shell; user-selected PDF files are still processed locally in the browser and are not uploaded.
- Offline behavior should be confirmed on the deployed HTTPS URL after the first full load.
