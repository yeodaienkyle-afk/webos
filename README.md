# WebOS (mirror of os.shivam.click)

A copy of the WebOS single-page app served at https://os.shivam.click/ (v0.1.0, built with Vite,
plain client-side app, files under `assets/`).

## What changed

The Browser app's optional web-proxy integration was removed, because the default proxy
(`scramjet.mercurywork.shop`) is blocked:

- the default proxy address is now empty and the Browser always uses plain frames;
- the "Web proxy" section in Settings -> Browser, its settings-search entry, the proxy items in
  the Browser menu and the proxy buttons in the Browser hint are gone;
- saved settings that still hold the old proxy address are ignored (engine falls back to `frames`).

No references to that proxy host remain in the bundle.

## Running

It is a static site. Serve this folder from the root of a domain (e.g. `npx serve .`, Vercel,
Netlify). It uses absolute paths (`/assets/...`), so it has to be at the domain root rather than
under a sub-folder.
