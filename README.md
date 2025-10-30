```markdown
# Arabic Text Converter — Website (30Bitt/arabic-text-converter)

This repository contains a small static website to distribute the Arabic Text Converter application.

Files:
- index.html — main web page
- style.css — styles
- script.js — frontend logic (download handling, Releases lookup, upload UI)
- .nojekyll — ensures GitHub Pages does not ignore files starting with `_`
- .gitignore — recommended ignores

Important design decision:
- Executable file (ArabicTextConverter.exe) is NOT stored in this repository. Use GitHub Releases to host the binary and let script.js fetch the file from the latest release. This avoids large files in the git history and simplifies updates.

How to add the EXE file to the site:

1. Create the repository and push these files (see commands below).
2. Create a GitHub Release and upload `ArabicTextConverter.exe` as an asset:
   - In the repo UI: "Releases" → "Draft a new release" → upload the EXE as an asset.
   - Or using the GitHub CLI: `gh release create v1.0.0 files/ArabicTextConverter.exe --title "v1.0.0" --notes "Initial release"`
3. script.js will automatically attempt to read the latest release and use the release asset named `ArabicTextConverter.exe`. If you prefer a manual link, open `script.js` and set `MANUAL_DOWNLOAD_URL` to the direct download link.

Git / GitHub (recommended) — using GitHub CLI (gh)
1. Authenticate:
   - `gh auth login`
2. Create the repo (local directory already prepared):
   - `gh repo create 30Bitt/arabic-text-converter --public --source=. --remote=origin --push`
3. If you used git instead of gh:
   - `git init`
   - `git add .`
   - `git commit -m "Initial commit — website files"`
   - `gh repo create 30Bitt/arabic-text-converter --public --source=. --remote=origin`
   - `git push -u origin main`

Create a Release and upload the EXE (gh)
- `gh release create v1.0.0 ./path/to/ArabicTextConverter.exe --title "v1.0.0" --notes "Initial release"`

Alternative Release upload via web UI:
- Repository → Releases → Draft a new release → Upload the EXE asset → Publish release

Enable GitHub Pages
- Go to repository Settings → Pages → Source → Branch: `main` (root) → Save
- Or use `gh` (if available) to set up pages deployment or use the web UI.

Security note
- The "developer password" in script.js is visible to anyone who views repository source. For true secure uploads, implement a server-side authenticated upload endpoint (e.g., a small Node/Express server protecting the upload endpoint) and remove the password from client JS.

If you'd like, I can provide:
- A small Node/Express example for secure uploads to create a Release via GitHub API (requires PAT).
- A zip archive of these files for easy uploading.

```