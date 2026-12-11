# Igor's Personal Website

My new personal website, with statements, blog-posts, cv, projects and misc content.

Built with [Astro](https://astro.build) (static output) and Tailwind v4. No client-side
JavaScript ships.

## Development

```sh
npm install
npm run dev      # local dev server
npm run check    # type + template diagnostics
npm run build    # static output to dist/
npm run preview  # serve the built output
```

## Design

The landing page is implemented from two Figma frames, `Landing_computer` and
`Landing_Mobile_prototype`. Its colours, type scale, and measures live as tokens in
`src/styles/global.css` under `@theme` — type and spacing are the desktop frame's
values scaled 1.2x for on-screen readability.

The phone frame is the same page under responsive rules, not a separate layout: the
wordmark breaks to two lines, the nav becomes two rows of three, and the portrait is
cropped to a landscape box above the prose.

Components should not hardcode design values; add a token instead, so the sections
still to be built stay consistent without re-deriving the design.

### Departures from the Figma frames

Changes made after the first implementation, tried out on screen rather than in
Figma. The tokens in `global.css` note their original Figma value alongside.

- **Body text 1.25rem** (Figma: 1.05rem). EB Garamond's small x-height read small
  on screen; this also brings the prose to ~75 characters per line.
  `--text-section` rose to 1.5rem so titles stay above body text.
- **Portrait keeps its own proportions.** It used to stretch to the prose
  column's height and was cropped as the copy grew; it now sits at the top of
  its column, uncropped.
- **Wider portrait and page column** — `--spacing-figure` 22rem,
  `--container-column` 66rem — to fill wide screens without lengthening lines.
  `--spacing-summary` widened to 28rem so the blog index fills the new width.
- **Masthead padding** (`--spacing-masthead-pad`) gives the wordmark room above
  and below.
- **Lists page**: intro, links to one page per category, and the Borges
  epigraph in a right-hand pane mirroring the landing portrait (marked as an
  experiment in `src/pages/lists.astro`).

## Content

Blog posts are markdown files in `src/content/blog/`; lists are markdown files
in `src/content/lists/`, one per category, served at `/lists/<file-name>`. Both
schemas are in `src/content.config.ts`. Markdown bodies share the `.prose`
styles at the end of `src/styles/global.css`.

## License

The MIT License in this repository applies to the site's source code:
templates, stylesheets, scripts, and configuration.

Written content and images (everything under /content and /assets/img)
is © 2026 Igor de Camargo e Souza Câmara, all rights reserved.
