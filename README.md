# Relationship Map (`dev26`)

## Overview
This project is part of my first-year ICT Engineering orientation studies at Tampere University of Applied Sciences (TAMK) in Autumn 2026. It adapts and customizes an interactive **Relationship Map** web application to reflect personal study goals, software engineering interests, and life as an international student in Finland.

## Repository & Deployment Structure
- **GitHub Repository:** https://github.com/Chakraborty08/dev26-relations.git
- **TUNI SSH Server:** `linux-ssh2.tuni.fi` (User ID: `trk385`)
- **Deployed Directories under `~/public_html/dev26/`:**
  - `relations-v1`: Initial static web deployment (`index.html` and `Relationship map_files/`).
  - `relations-v2`: Git-managed deployment cloned from GitHub (`main` branch) with customized prompts.
  - `relations`: Copy of the `relations-v2` build prepared under `~/public_html/dev26/relations`.

## Target Web URLs
- `https://homepages.tuni.fi/trk385/dev26/relations-v1/`
- `https://homepages.tuni.fi/trk385/dev26/relations-v2/`
- `https://homepages.tuni.fi/trk385/dev26/relations/`

## Customizations Made (`relations-v2`)
In `Relationship map_files/app.js.download`, the `prompts` array was updated in English to focus on themes relevant to software engineering coursework, coding practice, debugging, side projects, and adapting to studying abroad.

## Verification & Server Access Note
- Local files were committed and pushed to the `main` branch on GitHub, and directory/file permissions on `linux-ssh2.tuni.fi` were set (`755` / `a+rX`) across `~`, `~/public_html`, `~/public_html/dev26`, `relations-v1`, `relations-v2`, and `relations`.
- Requesting `https://homepages.tuni.fi/trk385/...` currently returns **HTTP 403 Forbidden** from the web server (`Apache/2`), while `https://homepages.tuni.fi/riya.chakraborty/...` returns **HTTP 404 Not Found**. The deployment files, directory layout, and Git history are in place on the server and GitHub for review.
