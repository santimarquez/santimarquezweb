# Recent Changes

Changelog for the personal leadership site. Update this file after notable code or structure changes.

## 2026-02-22

- **Homepage positioning:** Reworked EN/ES homepage copy to target Senior Software Engineer roles instead of engineering leadership, then refined it toward Staff-level scope. Updated metadata, hero messaging, experience summaries, featured project blurbs, and contact CTA.

- **Project CTAs:** Added `ProjectGithubLink.astro` and `ProjectPlayGameLink.astro` (`src/components/ui/`). Snacks project pages use both; **santimarquez.es** project pages link to [santimarquezweb](https://github.com/santimarquez/santimarquezweb) with the same GitHub card. Nav on santimarquez-es pages matches the snacks layout (back + actions row).

- Initial AI-driven setup: `.cursorrules`, `CURSOR.md`, `CURSOR_QUICK_START.md`, `ai/README.md` updated for this repo.
- Created folder structure: `src/` (components, layouts, pages, content, styles, i18n), `public/`, and `ai/` (context, docs, skills, agents, prompts).
- Added `ai/context/` with PROJECT_STRUCTURE.md, RECENT_CHANGES.md, COMMON_PATTERNS.md, TECH_STACK.md, CODING_STANDARDS.md.
- Project positioning: recruiter-optimized Engineering Manager site; Astro, TypeScript, Tailwind, Motion One, i18n EN/ES, Docker/Traefik-ready.
