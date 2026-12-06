# Documentation: `src/index.css`

### 🎯 Purpose & Scope
Global base stylesheet establishing the visual foundation, typography, color scheme, and interactive element behavior for the application. Serves as the single source of truth for theming (light/dark mode preference), CSS custom properties, and base UI styling. Solves cross-component consistency and enables dark mode support via `prefers-color-scheme` media query without JavaScript intervention.

### 🏗️ Architecture & Component Design
- **Design Patterns Applied**: CSS Custom Properties (variables) for theming, media-query-driven theming switch, base reset/normalize via universal selectors, cascading specificity management.
- **Interacting Components & Callers**: Imported by `src/main.jsx` via `<link>` or JS import (Vite handles CSS imports). All component files inherit these base styles; `src/ProductDetails.jsx` utilizes `.details-container`, `.timeline`, `.timeline-item`, `.timeline-dot`, `.timeline-content`, `.details-text`, and `.qr-button` classes defined implicitly through className references (note: actual CSS for these classes is absent from this file; this file provides the base, component-specific styles may be expected in `src/App.css` or scoped solutions).
- **Class/Module Structure**: Single-module CSS file utilizing `:root` for variable declaration, type-selective rules (`a`, `button`), pseudo-state rules (`:hover`, `:focus`, `:focus-visible`), and a responsive media block.

### 📦 Key Functions / Classes
| Name | Type | Description |
|------|------|-------------|
| `:root` | CSS Rule Set | Declares CSS custom properties (`--font-family`, `--line-height`, `--color-scheme`, `--color`, `--background-color`, `--font-synthesis`, `--text-rendering`, `--webkit-font-smoothing`, `--moz-osx-font-smoothing`). Enables theme variables for the entire document. |
| `a` | CSS Rule | Styles unvisited links: `font-weight: 500`, `color: #646cff`, `text-decoration: inherit`. Hover state targets `#535bf2`. |
| `a:hover` | CSS Rule | Hover state for links, color transition to `#747bff` (in light scheme override). |
| `body` | CSS Rule | Page layout: `margin: 0`, `display: flex`, `place-items: center`, `min-width: 320px`, `min-height: 100vh`. Establishes full-viewport centering flex container. |
| `h1` | CSS Rule | Typography: `font-size: 3.2em`, `line-height: 1.1`. |
| `button` | CSS Rule | Interactive button: `border-radius: 8px`, `border: 1px solid transparent`, `padding: 0.6em 1.2em`, `font-size: 1em`, `font-weight: 500`, `font-family: inherit`, `background-color: #1a1a1a`, `cursor: pointer`, `transition: border-color 0.25s`. |
| `button:hover` | CSS Rule | Hover border-color transitions to `#646cff` (light) or `#535bf2` (dark). |
| `button:focus, button:focus-visible` | CSS Rule | Accessibility outline: `outline: 4px auto -webkit-focus-ring-color`. Ensures keyboard navigability. |
| `@media (prefers-color-scheme: light)` | CSS Rule Block | Light-mode override: sets `color: #213547`, `background-color: #ffffff`, `a:hover: color: #747bff`, `button: background-color: #f9f9f9`. Overrides root variables for systems set to light mode. |

### ⚙️ Logic Flow & Implementation Details
1. **Variable Initialization**: `:root` block executes on page load, defining all CSS custom properties used throughout the stylesheet and enabling theme switching via media queries.
2. **Base Layout**: `body` rules center the viewport content using `display: flex` + `place-items: center`, setting `min-height: 100vh` to fill the viewport.
3. **Typographic Scaling**: `h1` and inherited `font-family`/`line-height` establish readable hierarchy; `font-synthesis: none` prevents synthetic bold/italic, preserving accessibility.
4. **Link & Button Styling**: `a` and `button` rules provide consistent interactive aesthetics; `transition: border-color 0.25s` on `button` ensures smooth visual feedback.
5. **Accessibility Focus States**: `button:focus, button:focus-visible` ensures keyboard users receive visible outlines, meeting WCAG contrast and focus visibility guidelines.
6. **Responsive Theming**: `@media (prefers-color-scheme: light)` block overrides root variables when the user's OS is set to light mode, achieving a full dark/light theme swap without JavaScript. The dark defaults (`#242424`, `#1a1a1a`, `rgba(255,255,255,0.87)`) are retained as the fallback.
7. **No Runtime Interaction**: All styles are static/CSS-native; no JavaScript logic resides in this file.

### 🔗 Dependencies & Integrations
- **Internal**: Imported by `src/main.jsx` (via standard CSS import mechanism in Vite/React).
- **External**: None. Pure CSS with no external dependencies, frameworks, or CDN links. Utilizes standard CSS features (custom properties, media queries, pseudo-classes) supported in all modern browsers.