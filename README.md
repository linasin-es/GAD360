# GAD360 — ARISE for Equality
An initiative of Linasin Elementary School.

## Publish on GitHub Pages
Extract the ZIP and upload the contents (not the enclosing folder) to the root of your public repository. Keep the `assets`, `content` and `resources` directories intact. Commit to main, then Settings > Pages > Deploy from a branch > main / (root). No build process or server required.

## Update only one category
- Learn: `content/learn.js` (modules, quizzes and reference list). Keep existing reference indices and unique module IDs; Train uses Learn modules to build its packages.
- Train: `content/train.js` (training decks and FGD activities). Upload additional deck files into `resources/` and update their paths.
- Studio: `content/studio.js` (campaign labels, messages and palettes).
- Templates: `content/templates.js` (editable document templates).
- Connect: `content/connect.js` (cards and referral links).
Change only the corresponding file in GitHub; commit it. Refresh the live site after deployment. No need to upload the whole website for a content-only update. The scripts use ordinary JavaScript assignments with JSON-formatted data. Preserve the first two lines and final semicolon.

## Settings and feedback
Edit `config.js` to set an approved feedback form response URL (`feedbackFormUrl`), organization, optional contact email and repository URL. Without a form link feedback is exported locally, not automatically submitted. Do not post participant data or private case details.

## Content review and permissions
Resources are locally developed supplementary samples. Verify sources, obtain qualified content review and institutional authorization before formal use. Do not represent the resources as official or accredited training. The school logo is supplied by the project owner; obtain permission for reuse. Users can replace it in Studio. Third-party materials are linked rather than redistributed. The profile images stay on the device.

## Offline
Open index.html directly with the extracted folder intact. Core functions run offline; external links and online feedback require connectivity.
