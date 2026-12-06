# Exel Tan's personal home page

A small, static personal website inspired by the traditional directory layout of the Berkshire Hathaway website. It favors content, readability, semantic HTML, and minimal monochrome styling over decoration. There are no frameworks, build steps, or runtime dependencies.

## Files

- `index.html` — introduction and home page directory
- `experience.html` — professional experience
- `resume.html` — embedded resume, open link, and download link
- `projects.html` — project directory
- `styles.css` — shared layout, typography, and responsive styles
- `LianExelbertTanCV.pdf` — original resume
- `AGENTS.md` — guidance for future coding agents

## Local use

Open `index.html` in a browser. No server is required. PDF display depends on browser support; the resume page also provides open and download links.

## GitHub Pages

Push these files to a GitHub repository. In **Settings → Pages**, choose **Deploy from a branch**, select the branch and root folder containing the site, and save. Visit the published URL shown in the Pages settings. All local links are relative, so the site also works under a repository subpath.

## Updating content

- **Resume:** Replace `LianExelbertTanCV.pdf` only when intentionally updating the original resume. If using a different filename, update every PDF link and the object in `resume.html` and the filename above. Check the embedded view, open link, and download link afterward.
- **Projects:** Add accurate entries to the list in `projects.html`; include repository links only when verified.
- Keep professional information consistent with verified details and update the copyright year as appropriate.
