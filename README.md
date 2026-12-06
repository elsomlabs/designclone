# DesignClone

**An Elsom Labs tool.** Point an AI coding agent at a website URL and it rebuilds that site as a clean, editable Next.js app — real content, real assets, responsive layout and working interactions.

## Quick start

1. Clone this repository and install dependencies:

   ```bash
   git clone https://github.com/elsomlabs/designclone.git
   cd designclone
   npm install
   npm run check
   ```

2. Open the folder in your coding agent (Claude Code, Cursor, Codex or OpenCode) with browser access turned on, then run:

   ```text
   /clone-website https://example.com
   ```

   You can pass more than one URL to rebuild several pages. Once it's built, ask the agent for any changes.

## Prerequisites

- [Node.js](https://nodejs.org/) 24 or newer
- An AI coding agent with browser access

## Tech stack

- **Next.js 16** — App Router, React 19, TypeScript strict
- **shadcn/ui** — Base UI primitives + Tailwind CSS v4
- **Tailwind CSS v4** — oklch design tokens
- **Lucide React** — default icons (replaced by extracted SVGs during cloning)

## How it works

The `/clone-website` workflow runs in four steps:

1. **Map** — match each source URL to a local route and keep any existing work.
2. **Observe** — inspect desktop and mobile layouts, pull the real fonts and assets, and try every menu, tab, carousel and hover state.
3. **Build** — write editable components with working interactions.
4. **Compare** — view source and local pages side by side at the same size and state, fix the differences, and run the production check.

Framer sites and animated pages (sticky scenes, scroll- and time-driven motion) have their own inspection guidance. Each run delivers a route map, run instructions, comparison screenshots and a list of any remaining gaps.

## Use cases

- **Platform migration** — move a site you own off WordPress, Webflow or Squarespace onto Next.js
- **Lost source code** — recover a modern codebase for a live site whose code is gone
- **Design research** — take apart how a site achieves its layout, animation and responsive behaviour, then build your own design on top

## Responsible use

Don't use this for phishing, impersonation, or passing off someone else's logos, brand assets or copy as your own. Check a site's terms before reproducing it.

## Project structure

```
src/
  app/              # Next.js routes
  components/       # React components
    ui/             # shadcn/ui primitives
    sites/<site>/   # Source-specific components and extracted SVGs
  lib/utils.ts      # cn() utility
  types/            # TypeScript interfaces
  hooks/            # Custom React hooks
public/
  sites/<site>/     # Source-specific images, fonts, videos and other assets
docs/
  research/<site>/  # Page brief, asset map and inspection evidence
  design-references/ # Screenshots
.agents/skills/
  clone-website/    # The cloning workflow and inspection references
.claude/commands/
  clone-website.md  # Claude Code entry point for /clone-website
AGENTS.md           # Agent instructions (single source of truth)
CLAUDE.md           # Claude Code config (imports AGENTS.md)
```

## Commands

```bash
npm run dev        # Start dev server
npm run build      # Production build
npm run lint       # ESLint check
npm run typecheck  # TypeScript check
npm run check      # Lint + typecheck + build
```

### Docker

```bash
docker compose up app --build  # Build and run the app
docker compose up dev --build  # Dev mode on port 3001
```

## Agent support

The workflow lives in one place, `.agents/skills/clone-website/`, which Codex, Cursor and OpenCode read directly. Claude Code reaches it through the short command file at `.claude/commands/clone-website.md`, so `/clone-website` works the same everywhere.

## License

MIT — see [LICENSE](LICENSE).
