
# When it’s 8:00 PM Monday in Brisbane

A tiny static page that shows **the visitor's local time** corresponding to **8:00 PM Monday in Brisbane (Australia/Brisbane)** for the *next upcoming Monday*. It also shows a live countdown and offers a one-click `.ics` download for that occurrence.

## Quick publish on GitHub Pages

1. Create a new public repository, e.g. `brisbane-monday-8pm`.
2. Upload `index.html` (this file) to the repository root (or commit via Git).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` / `/ (root)` → **Save**
5. Your link will be `https://YOUR-USERNAME.github.io/brisbane-monday-8pm/`

> Tip: If you want this to live at `https://YOUR-USERNAME.github.io/`, create a repo named `YOUR-USERNAME.github.io` and put the page in that repo instead.

## Customisation

- To change the reference time/day, update the `nextMonday20Brisbane` function in the script.
- Add more instances (e.g. Wednesday 7 PM Brisbane) by duplicating the card logic and computing extra targets.
- For a custom domain:
  - Add your domain in **Settings → Pages**.
  - Create a `CNAME` file in the repo with your domain (e.g. `time.mydomain.com`).
  - Point your DNS `CNAME` to `YOUR-USERNAME.github.io`.

No frameworks, no build steps — just a single HTML file.
