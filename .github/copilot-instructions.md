# Mona Mayhem — Copilot Instructions

This is a **GitHub Copilot workshop starter** for building a retro arcade-themed GitHub contribution battle arena. The repo contains both a minimal Astro scaffold (for learners to build) and a comprehensive workshop platform (in `docs/` and `workshop/`).

## Quick Reference

### Build & Dev Commands

```bash
npm install              # Install dependencies (@astrojs/node, astro)
npm run dev             # Start dev server on http://localhost:4321
npm run build           # Build for production (generates Node.js SSR bundle)
npm run preview         # Preview production build locally
npm run astro           # Run astro CLI directly
```

No linting, testing, or type-checking scripts exist yet — the project is intentionally minimal to be built during the workshop.

## Architecture & Context

### Purpose

This is a workshop template with two layers:

1. **Workshop Platform** (`docs/`, `workshop/`): Static site hosting markdown lessons with VS Code/CLI track toggles, theme switching, checklist persistence, and interactive code copy buttons. Deployed to GitHub Pages.
2. **Astro App** (`src/`): The app learners build during the workshop. Currently:
   - `src/pages/index.astro` — placeholder homepage (intentionally minimal)
   - `src/pages/api/contributions/[username].ts` — stub endpoint that returns 501 Not Implemented

### Stack

- **Framework**: Astro v5 with `@astrojs/node` adapter (SSR on Node.js)
- **Runtime**: Node.js (22+)
- **Language**: TypeScript (using Astro's strict tsconfig)
- **Build**: Astro's standard build pipeline
- **Styling**: Plain CSS (intended for implementation during workshop)
- **No**: React, Vue, Svelte, or other UI frameworks (workshop teaches plain HTML + CSS)

### File Structure

```
src/
  pages/
    index.astro              # Main battle page (build here)
    api/
      contributions/
        [username].ts        # API route for GitHub data (build here)
  
workshop/                    # Content for workshop steps (do not edit)
  00-overview.md
  01-setup.md
  02-plan-and-scaffold.md
  03-agent-mode.md
  04-design-vibes.md
  05-polish.md
  06-bonus.md
  es/, pt_BR/               # Translated versions
  
docs/                        # Workshop platform (pre-built static site)
  index.html                # Landing page with track toggle
  step.html                 # Dynamic markdown renderer
  step.css, styles.css      # Retro arcade theming
  theme-toggle.js
  light-theme.css
  
.devcontainer/
  devcontainer.json         # Pre-configured: Node 22 + Astro + Copilot extensions
  
.github/
  workflows/
    deploy.yml              # Deploys docs/ + workshop/ to GitHub Pages
```

### Key Implementation Points

**GitHub Data Endpoint**: The API route at `src/pages/api/contributions/[username].ts` needs to fetch from `https://github.com/{username}.contribs` and return JSON. This endpoint acts as a CORS proxy for the browser.

**Battle Page Interaction**: `src/pages/index.astro` should accept two usernames, call the `/api/contributions/` endpoint for each, and compare their contribution graphs (totals, streaks, etc.) in a retro arcade game aesthetic.

**Workshop Content is Read-Only**: The `workshop/` and `docs/` directories are fixtures — changes here don't affect the app. Teach Copilot to focus implementation requests on `src/` only.

## Conventions

### TypeScript

- Use Astro's strict tsconfig (`extends: "astro/tsconfigs/strict"`)
- API routes export `APIRoute` with explicit type annotations
- Set `prerender = false` for dynamic routes
- Import types with `import type { ... } from 'astro'`

### Astro Pages & Routes

- Pages go in `src/pages/`
- Dynamic routes use `[param]` or `[...slug]` syntax
- API routes export `GET`, `POST`, etc. as constants
- `.astro` files are Astro components (mix HTML, JSX, and Astro syntax)
- No JSX/TypeScript in `.astro` frontmatter; use `<script>` for client-side logic

### Code Style

- Minimal comments — code should be self-explanatory
- Use semantic HTML (no div soup)
- CSS is plain (no frameworks) — organize by logical section with comments

### Deployment

- CI/CD only deploys `docs/` + `workshop/` to GitHub Pages (see `deploy.yml`)
- The Astro app is not currently deployed by CI
- Local builds produce `dist/` (which is gitignored)

## Workshop Context for Agents

When responding to implementation requests in this repo:

1. **Focus on `src/` only** — this is what learners are building
2. **Keep it simple** — favor plain HTML + CSS over complex frameworks
3. **Retro arcade aesthetic** — if styling is mentioned, lean into the 80s/90s arcade vibe (neon colors, pixel fonts are fine)
4. **Reference the workshop steps** — learners may ask about Part 02 (Plan & Scaffold), Part 03 (Build the Game), Part 04 (Design-First), Part 05 (Polish)
5. **CORS proxy pattern** — the `/api/contributions/[username]` endpoint should fetch external GitHub data server-side and return JSON to avoid client-side CORS issues
6. **No external data storage** — this is a workshop, not a production app; in-memory state and localStorage are fine for now

## Development Notes

- Use the `.devcontainer/` to get a pre-configured Node 22 + Astro environment in VS Code
- Hot reload is automatic when running `npm run dev` — changes to `.astro`, `.ts`, and `.css` files trigger instant refresh
- If routes don't appear, restart the dev server
- Browser DevTools is your friend — open the Network tab to debug API calls
