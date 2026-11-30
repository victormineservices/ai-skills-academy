# AI Skills Academy

The public website for AI Skills Academy: practical AI education for beginners,
students, entrepreneurs, and professionals.

## Run locally

This is a static website with no build step or package installation:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish with GitHub Pages

The repository includes a GitHub Actions workflow at
`.github/workflows/pages.yml`. It publishes the static site to GitHub Pages
whenever changes are pushed to `main`, or when manually started from the
Actions tab.

To enable it, open the repository's **Settings → Pages**, choose **GitHub
Actions** as the build and deployment source, and save. The first successful
workflow run will publish the site and show its URL in the Pages settings.
Subsequent pushes to `main` deploy automatically.

The site only links to the two WhatsApp Business numbers provided in the
project brief. Social profile links are omitted until the official account
URLs are supplied. No course purchases, user accounts, or AI services are
connected yet.

## Project files

- `index.html` — landing page and learning paths
- `styles.css` — responsive visual system
- `script.js` — mobile navigation and interaction details

## Before launch

- Confirm the contact numbers and public wording.
- Add the official social profile URLs.
- Add real course dates, pricing, instructor details, and enrollment links
  before advertising any courses.
- Test the published Replit deployment on mobile and desktop.
