# A Small Gift — Render-ready website

This is a static HTML/CSS/JavaScript website. It does not need Node.js, Python, a database, or environment variables.

## Deploy on Render

1. Extract this ZIP.
2. Push the contents of this folder to a new GitHub repository (make sure `index.html` is at the repository root).
3. In Render, choose **New → Static Site** and connect that GitHub repository.
4. Use these settings:
   - **Branch:** `main` (or the branch you pushed)
   - **Root Directory:** leave blank
   - **Build Command:** leave blank
   - **Publish Directory:** `.`
5. Click **Create Static Site**.

Render will publish `index.html` directly. Every visit starts at the gift question page; pressing **Yes** opens the flower gift. The **No** button moves when approached.

## About the supplied ZIP

The uploaded archive contained a Python/Pygame source script, not an existing website. It did not include a web entry point or a complete run/export setup. This ZIP therefore provides a self-contained browser version of the requested gift flow, with an animated flower scene, rather than claiming to run that Python script on Render.
