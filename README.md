![Seasons Computing](seasonscomputing-logo.png)

# Seasons Computing Website

[Seasons Computing](https://seasonscomputing.com)

## Overview

This project is a single-page portfolio website for Ted V. Kremer, operating
under the brand "Seasons Computing", plus a markdown viewer. It
showcases professional experience, services, and contact information through a
modern, responsive web interface.

## Getting Started

1. Serve the repository root with any static server so ES modules and fonts load
   from the same origin. Examples:
   - `python3 -m http.server 8000`
   - `npx serve .`
2. Open `http://localhost:8000/` to verify the page loads, the hero carousel
   auto-advances, and the indicator dots respond to clicks. Avoid `file://`
   since fonts will fail to load due to CORS.
3. Open `http://localhost:8000/markdown.html?documentation/tvk-resume-2026.md` to view the
   markdown resume and its generated index.

## Technology Stack

- **Frontend Framework**: Vanilla JavaScript (ES6 Modules)
- **Markup**: HTML5
- **Styling**: CSS3 with Custom Properties (CSS Variables)
- **Fonts**: Custom web fonts (Varino, Comfortaa, Rock Salt) served locally via
  WOFF2
- **Assets**: Static images and fonts
- **Build System**: None (static files served directly)

## Project Structure

```text
seacom-portfolio/
├── cspell.json
├── dprint.json
├── README.md
├── index.html                 # Main HTML entry point
├── markdown.html              # Markdown viewer
├── seasonscomputing-logo.png  # README logo
├── documentation/             # Markdown documents
│   ├── CONSTITUTION*.md
│   ├── tvk-resume-2026.md
│   └── tvk-mod-*.md
├── assets/                    # Static assets
│   ├── Comfortaa-Regular.woff2
│   ├── favicon.png
│   ├── logo.png
│   ├── RockSalt-Regular.woff2
│   └── Varino-Regular.woff2
├── modules/                   # JavaScript modules
│   ├── Carousel.js
│   ├── Markdown.js
│   ├── utils.js
│   └── Website.js
├── styles/                    # CSS stylesheets
│   ├── Carousel.css
│   ├── Markdown.css
│   └── index.css
└── vendors/                   # Vendored browser dependencies
    └── marked.esm.js
```

## Architecture Patterns

### Modular JavaScript Architecture

The application uses ES6 modules to organize code into reusable
components:

- **Website Class**: Singleton pattern for application initialization and global
  state management
- **Carousel Class**: Component-based architecture for interactive carousel
  functionality
- **Markdown Utilities**: Load markdown, render HTML, and build a numbered
  table of contents for the resume viewer

### CSS Design System

A comprehensive design system built with CSS custom properties:

- **Color Palette**: Gradient-based color scheme with semantic naming
- **Typography**: Multiple font families for branding and readability
- **Layout System**: Flexbox and Grid-based responsive layouts
- **Component Styles**: Modular CSS for reusable UI components

### Component Structure

#### Website Component

- Acts as the main application controller
- Manages initialization of sub-components
- Uses singleton pattern for global access

#### Carousel Component

- Handles slide transitions and navigation
- Implements automatic cycling with configurable duration
- Supports manual navigation via indicator buttons
- Uses CSS transforms for smooth animations

#### Markdown Viewer

- Loads markdown content via fetch and renders it to HTML
- Builds a numbered index from section headings
- Adds a mobile menu for the index on smaller screens

## Key Features

- **Responsive Design**: Mobile-first approach with fluid typography and
  adaptive layouts
- **Interactive Carousel**: Auto-advancing hero section with manual controls
- **Accessibility**: ARIA attributes and keyboard navigation support
- **Performance**: Font preloading and optimized asset loading
- **Visual Effects**: CSS animations, gradients, and backdrop filters
- **Resume Viewer**: Markdown-powered resume with a linked index

## Development Notes

- Keep preload `href`s in `index.html` aligned with `@font-face` `src` URLs in
  `styles/index.css`.
- When updating the resume, verify `markdown.html?documentation/tvk-resume-2026.md` renders
  headings and index anchors correctly.
- CSS variables drive spacing, colors, and typography; tweak them in `:root`
  and check responsive overrides.
- If you change carousel markup, keep ARIA roles/labels in sync with
  `Carousel.js` expectations.
- No bundler or minifier—keep assets lightweight and paths relative to the root.

## Data Flow

1. **Initialization**: `Website.bootstrap()` creates the singleton instance
2. **DOM Ready**: Event listener triggers component initialization
3. **Component Setup**: Carousel initializes slides, indicators, and event
   handlers
4. **Interaction**: User interactions trigger state changes and visual updates

## Testing & QA

There is no automated test suite. Perform a manual pass:

- Load locally and confirm fonts render without console 404s (avoid `file://`).
- Resize to mobile widths to check layout and carousel controls.
- Tab through carousel dots and links to ensure focus styles remain visible.

## Deployment

The application consists of static files that can be served by any web server.
No server-side processing or build steps are required.

## Contributing Workflow

- Use feature branches and keep changes scoped.
- Run a local static serve and smoke-test before pushing.
- Update this README when changing structure, assets, or commands.
- Default to ASCII and align with existing formatting and comment style.

## Browser Support

Modern browsers supporting ES6 modules and CSS custom properties (Chrome,
Firefox, Safari, Edge).
