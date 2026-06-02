# Repository Guidelines

## Project Structure & Module Organization

This is a small static web app. The current application lives in `index.html`, which contains the HTML markup, embedded CSS, and page content for the Taskly interface. There are no separate source, test, or asset directories yet. If the app grows, keep files organized by purpose:

- `index.html` for the app shell and semantic markup.
- `styles/` for extracted CSS modules.
- `scripts/` for browser JavaScript.
- `assets/` for images, icons, and fonts.
- `tests/` for automated checks.

Keep user-facing Japanese copy consistent with the existing interface unless a change explicitly updates the product language.

## Build, Test, and Development Commands

No package manager, build step, or dev server is required at present. Open the app directly in a browser:

```sh
open /Users/sunagaku/Desktop/codexbook/index.html
```

For a local HTTP server, use:

```sh
python3 -m http.server 8000
```

Run that command from `/Users/sunagaku/Desktop/codexbook`, then visit `http://localhost:8000`.

## Coding Style & Naming Conventions

Use two-space indentation for HTML and CSS. Prefer semantic HTML elements such as `main`, `header`, `section`, and `article`. CSS class names should stay lowercase and hyphenated, as in `brand-mark`, `task-input`, and `add-button`. Keep custom properties in `:root` for shared colors, spacing, and shadows. Avoid inline styles on elements; add or reuse classes instead.

## Testing Guidelines

There is no automated test framework configured. Validate changes manually in a browser at desktop and mobile widths, especially around the task list, form layout, and Japanese text wrapping. When adding JavaScript, add tests under `tests/` and document the test command here.

## Commit & Pull Request Guidelines

This folder currently has no git history, so no existing commit convention is available. Use concise Conventional Commit-style subjects when initializing history, for example `feat: add task filtering` or `fix: prevent mobile layout overflow`.

Pull requests should include a short change summary, manual test notes, and screenshots for visible UI changes. Link related issues when available.

