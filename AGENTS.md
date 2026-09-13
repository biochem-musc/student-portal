# AGENTS.md — AI Developer Context

Biochemistry Graduate Programs Student Portal (Mahidol University).  
Static site deployed on **GitHub Pages**.

## Core Constraints
1. **Static Only**: HTML5, Vanilla CSS3, Vanilla ES6 JS. **NO** Node.js, npm, bundlers, or frameworks.
2. **Relative Paths Only**: Never use leading `/` (e.g., use `../styles.css`, not `/styles.css`). Must support subpath hosting.
3. **Analytics**: Include `analytics.js` in `<head>` on **every** HTML page.
4. **Icons**: Lucide CDN (`<script src="https://unpkg.com/lucide@latest"></script>`), call `lucide.createIcons()` before `</body>`.

## Relative Paths Reference
| Location | `analytics.js` | `styles.css` | `index.html` | `download/` |
|---|---|---|---|---|
| Root (`./`) | `analytics.js` | `styles.css` | `index.html` | `download/*` |
| 1-Level (`new-students/`, `current-students/`) | `../analytics.js` | `../styles.css` | `../index.html` | `../download/*` |
| 2-Levels (`current-students/thesis-process/`) | `../../analytics.js` | `../../styles.css` | `../../index.html` | `../../download/*` |

## Design Tokens (`styles.css`)
- **Palette**: `--bg-warm: #FFF9F2`, `--white: #FFFFFF`, `--text-dark: #4A4A4A`, `--border-color: #e2e8f0`
- **Themes**: `--newbie-yellow: #FFEDC2`, `--current-teal: #A8DADC`, `--accent-orange: #F28482`, `--deep-orange: #E56B6F`
- **Status**: `--info-blue: #457B9D`, `--success-green: #81b29a`, `--warning-amber: #f59e0b`, `--warning-red: #ef4444`
- **Layout**: `.container` max-width 850px, border-radius 24–30px, shadow `0 10px 25px rgba(0,0,0,0.05)`. Font: Segoe UI / sans-serif.

## AI Pre-Completion Checklist
- [ ] Zero build/npm dependencies added.
- [ ] Strictly relative paths used for all links, assets, styles, scripts.
- [ ] `analytics.js` placed in `<head>`.
- [ ] Reused tokens from `styles.css`.
