---
name: ai-development-presentation
description: Editing and publishing the English and German versions of Working with AI in April 2026.
---

# Presentation

- Edit `ai-development-presentation.html` and `ai-development-presentation.de.html` together. Keep slide order aligned because the language links preserve the slide number.
- Both decks run directly in a browser. Use the arrow keys to navigate, click an image to enlarge it, and press Escape to close it. Check both versions after changes.
- Keep asset paths relative and match filename case. The slides use `images/` and link to `example-mcp.json`. Keep credentials in examples as placeholders.
- `2026-03.Ai Development.md` contains the talk notes. The PDF is a separate export. Files under `examples/` are teaching material.

# Publishing

- The private Gitmaster remote (`jnxprivate`) is primary. Keep `original` on that server only. Never merge its history into public `main` or push all branches to GitHub. In this checkout, `git push all main` sends the branch to Gitmaster and GitHub.
- On GitHub, `.github/workflows/pages.yml` publishes on pushes to `main`. It copies the English deck to `index.html` and includes both original HTML files, the images and the linked JSON example. The notes, PDF and example Markdown files stay out of the Pages site.
