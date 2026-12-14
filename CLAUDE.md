# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is the static website for **SULO (Simplified Upper Level Ontology)**, a minimal upper-level ontology for machine-readable knowledge representation. It is deployed to GitHub Pages at `https://AIDAVA-DEV.github.io/sulo-website/`.

## Architecture

The site is a **no-build static site** — no npm, no bundler, no build step. React 18 and Babel are loaded via CDN (`unpkg.com`), and JSX is compiled in-browser at runtime.

| File | Role |
|------|------|
| `index.html` | Entry point; mounts React app, loads CDN scripts, embeds Tweaks panel |
| `sulo-sections.jsx` | All page sections as React components: `SULONav`, `Hero`, `Problem`, `BuildingBlocks`, `UseCases`, `Tutorials`, `Community`, `Publications`, `Download`, `Team`, `Footer` |
| `sulo-explorer.jsx` | `PostcardExplorer` (interactive SVG graph) and `AIDemo` (Text-to-KG using `window.claude.complete()`) |
| `policymakers.html` | Standalone plain-HTML page targeting EU policy audience; uses `styles.css` and `team-data.js`, no React |
| `styles.css` | Shared light-theme stylesheet loaded by both `index.html` and `policymakers.html` |
| `team-data.js` | Single source of truth for team member data (`window.TEAM_DATA`); loaded by both pages before any JSX |

The component composition in `index.html`:
```jsx
<SULONav /> <Hero /> <Problem /> <BuildingBlocks />
<PostcardExplorer /> <UseCases /> <AIDemo />
<Tutorials /> <Community /> <Publications /> <Download /> <Team /> <Footer />
```

## Serving locally

Since there is no build step, just serve the files with any static server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploying

Push to `main` — GitHub Pages redeploys automatically within ~1 minute. The `.nojekyll` file disables Jekyll processing.

```bash
git add <files>
git commit -m "..."
git push
```

## Key design details

- **Theme**: Light — background `#F7F9FC`, primary text `#1A2236`, muted text `#4A5568`/`#6B7FA3`/`#94A3B8`. Defined in `styles.css` and mirrored in `sulo-sections.jsx` inline styles.
- **Accent color**: `#00C9A7` (teal); the Tweaks panel in `index.html` lets users switch accent, background, font, and animation at runtime.
- **Fonts**: `Space Grotesk` (body) and `Space Mono` (monospace/labels), both from Google Fonts.
- **Shared CSS**: `styles.css` defines the full light-theme palette and all layout/component classes used by `policymakers.html`. `index.html` links it for the base reset and scrollbar; the React components use matching inline styles.
- **Shared team data**: `team-data.js` sets `window.TEAM_DATA`. `sulo-sections.jsx` reads it as `const TEAM = window.TEAM_DATA`. `policymakers.html` renders it via a vanilla JS script. To add/remove team members, edit only `team-data.js`.
- **AI demo**: `AIDemo` component in `sulo-explorer.jsx` calls `window.claude.complete()` — this only works in the Anthropic canvas environment. For self-hosted deployments, replace with a direct Anthropic API call.
- **SULO ontology data** (classes, relations, graph nodes/edges) is defined as plain JS constants at the top of each JSX file — `SULO_CLASSES`, `RELATIONS`, `GRAPH_NODES`, `GRAPH_EDGES` — not fetched from an external source.
