# AGENTS.md

## Purpose

This repository (`client-side-apps/index`, hosted via GitHub Pages at `https://client-side.app/`) is the index for all applications under the [`client-side-apps`](https://github.com/orgs/client-side-apps/repositories) GitHub organization.

When asked to update or sync this repo, list all non-meta app repositories from `https://github.com/orgs/client-side-apps/repositories` in both `index.html` and `README.md`.

## Sync Procedure

### 1. Fetch all organization repositories

Fetch all public repositories from the GitHub API (paginating if there are more than 100):

```bash
curl -s "https://api.github.com/orgs/client-side-apps/repos?per_page=100"
```

(Or `gh api orgs/client-side-apps/repos --paginate` if `gh` is available.)

### 2. Filter repositories

- **Exclude** organization/meta repositories: `index` and `.github`.
- **Exclude** archived or disabled repositories unless explicitly requested.
- **Include** all other public app repositories — including web ports (such as `*-web` repos) even when `has_pages` is `false` or GitHub's `homepage` field points to an upstream project.
- **Preserve** any standalone external apps already listed in `index.html` and `README.md` that live outside the `client-side-apps` organization (for example, `Stereo Viewer` at `https://stereo-viewer.com/`).

### 3. Resolve each app's live URL, display name, and icon

For each included repository:

1. **Live URL** (prefer `https://` and verify HTTP 200):
   - If the repository's GitHub `homepage` is on `*.client-side.app`, use it (upgrading `http://` to `https://` when HTTPS responds 200).
   - Otherwise, check `https://<repo-name-lowercase>.client-side.app/`.
   - If `<repo-name>` ends with `-web`, also check `https://<name-without--web-lowercase>.client-side.app/` (for example, `blender-web` -> `https://blender.client-side.app/`).
   - If none respond 200, check the repo's `CNAME` or `README.md` for a live URL; if not deployed yet, fall back to its GitHub repository URL (`https://github.com/client-side-apps/<repo>`).
2. **Display Name & Subtitle**:
   - Derive a concise, human-readable name from the app's `<title>`, web manifest `name`, or repository name (dropping redundant suffixes like `-web` or `client-side converter`, e.g., `PDF to SVG`, `Color Picker`, `Soundboard Maker`, `TrenchBroom`).
   - Preserve established port names (such as `BlendWeb` for `blender-web` and `Inkweb` for `inkscape-web`) and include a subtitle indicating the upstream app they are a port of (`Port of Blender`, `Port of Inkscape`).
3. **Icon** (for `index.html`):
   - Inspect the live app's `<link rel="icon">` / `<link rel="apple-touch-icon">` tags and common paths (`/icons/icon.svg`, `/icon.svg`, `/favicon.svg`, `/icon-192.png`, `/favicon.png`), verifying the URL returns HTTP 200.
   - Prefer SVG icons when available; otherwise use a crisp PNG icon (`icon-192.png`, `favicon.png`).
   - If the app has no working hosted icon, use `<span class="icon icon-fallback" aria-hidden="true">…</span>` with short initials instead of a broken `<img>`.

### 4. Update `index.html` and `README.md`

- Keep this site a zero-build static page (`index.html`, `README.md`, `CNAME`). Do not modify `CNAME`.
- **`index.html`**:
  - List every app inside `<ol class="app-list">` using:
    ```html
    <li>
      <a href="https://<app>.client-side.app/" class="app-icon">
        <img src="https://<app>.client-side.app/<icon-path>" alt="<App Name>" class="icon">
        <span class="app-name"><App Name></span>
        <!-- Optional, for web ports with a distinct name: -->
        <span class="app-subtitle">Port of <Upstream App></span>
      </a>
    </li>
    ```
  - For apps without a working icon URL, replace the `<img>` with:
    ```html
    <span class="icon icon-fallback" aria-hidden="true"><Initials></span>
    ```
  - Ensure every `<img>` `alt` attribute matches the app's display name.
- **`README.md`**:
  - Keep the list in the same order as `index.html`, using:
    ```markdown
    - [<App Name>](https://<live-url>/) ([GitHub](https://github.com/client-side-apps/<repo>))
    ```
  - For web ports with a subtitle, include `— port of <Upstream App>` before the GitHub link:
    ```markdown
    - [<App Name>](https://<live-url>/) — port of <Upstream App> ([GitHub](https://github.com/client-side-apps/<repo>))
    ```
  - If an app falls back to its GitHub URL because it has no live site yet, use `- [<App Name>](https://github.com/client-side-apps/<repo>)`.

### 5. Verify

Before finishing a sync:

- Confirm every non-meta public repo under `https://github.com/orgs/client-side-apps/repositories` is listed in both `index.html` and `README.md`.
- Verify all app links and icon URLs in `index.html` return HTTP 200.
- Verify `index.html` is valid HTML and renders cleanly with wrapping on narrow viewports.
