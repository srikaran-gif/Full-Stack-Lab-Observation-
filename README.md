# CS23403 – Full Stack Technologies Lab Journal

A GitHub Pages website for publishing a student's actual work and learning from each practical lab session.

## Files
- `index.html` — responsive journal website.
- `observations.json` — published session entries (starts empty).

## Publish on GitHub Pages
1. Create a public repository, for example `cs23403-fullstack-journal`.
2. Upload `index.html`, `observations.json`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. The published URL will be `https://YOUR-USERNAME.github.io/cs23403-fullstack-journal/`.

## Add a lab session and publish it
1. Open the published website and fill in the **Add a lab session** form.
2. Click **Add session to this browser**.
3. Click **Export observations.json**. This downloads the complete observation data.
4. In your GitHub repository, upload the downloaded `observations.json`, replacing the old file, and commit the change.
5. Refresh the website. The new session is now visible to anyone with the link.

## Important
GitHub Pages is static hosting. The form stores drafts in the current browser; it cannot directly write to the GitHub repository. Exporting and committing `observations.json` publishes the entries. Do not place a GitHub personal access token in frontend code.

Each entry should describe the student's actual session: work performed, tools/technologies used, outcomes and learning. It is intentionally not an aim/procedure/result lab-manual template.
